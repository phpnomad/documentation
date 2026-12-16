# Running PHPNomad in FrankenPHP Worker Mode

[FrankenPHP](https://frankenphp.dev) is a PHP app server built on the Caddy web server. In its
[worker mode](https://frankenphp.dev/docs/worker/), it boots your app once per thread and then serves many requests
from it. The [`phpnomad/frankenphp-integration`](https://github.com/phpnomad/frankenphp-integration) package makes a
PHPNomad app safe to run that way. Your controllers, services and PHPNomad interfaces stay as they are. The same entry
file also serves classic FrankenPHP and php-fpm.

## What worker mode is

In classic mode, PHP starts every request from nothing. It loads the app, runs every initializer, builds every object
the request needs, and then throws it all away. For an app with a heavy boot, such as one that builds a large GraphQL
schema, that setup can take most of each request's time.

In worker mode, FrankenPHP runs a worker script once per thread. The script boots the app and then waits in a loop. Each
pass through the loop handles one request. The boot runs once per thread, so a request does only its own work.

## Why PHPNomad needs the integration

PHPNomad's container builds each object once and keeps it for the life of the process. In classic mode the process
lives for one request, so that is safe. In worker mode the process lives for hundreds of requests, and two things go
wrong without help.

A controller that injects `Response` keeps the object it got when the container built it. Every later request writes
into that same object, so the status, headers and body of one request reach the next one. A holder object that
remembers the current tenant, user or scope also keeps that value into the next request unless something clears it.

The integration fixes both from the platform layer. It binds its own `Request` and `Response` that pass every call to
the objects for the request in progress. Before each request starts, it resets every container object that implements
`CanReset`. [Per-Request State and Resetting](/core-concepts/runtime/per-request-state) covers that contract.

Static properties and PHP's request globals are out of the container's reach. Your app keeps request data out of them.
[Static and Global State](/core-concepts/runtime/static-and-global-state) explains the rule and the PHPStan rules that
find it.

## Install the package

The package needs PHP 8.2 or later, `phpnomad/di` 2.1 or later, and a container that implements
`PHPNomad\Di\Interfaces\Resetter`. `phpnomad/di-container` 1.2 and later implements it.

```bash
composer require phpnomad/frankenphp-integration
```

Update the packages that reset their own state at the same time, so that their connections and clients are ready for
long-running processes. The [list of integrations that reset themselves](/core-concepts/runtime/per-request-state#integrations-that-reset-themselves)
gives the versions.

## Write the worker entry file

A service has one front controller. In worker mode, FrankenPHP runs it once per thread. Write it in three parts: the
boot, the one-time setup, and the per-request handler.

```php
<?php
// public/worker.php

require __DIR__ . '/../vendor/autoload.php';

use App\AppInitializer;
use App\Http\Request;        // your app's concrete Request
use App\Http\Response;       // your app's concrete Response
use App\Rest\RestStrategy;
use App\Rest\RateLimitMiddleware;
use PHPNomad\Core\Bootstrap\CoreInitializer;
use PHPNomad\Di\Container\Container;
use PHPNomad\FrankenPhp\Integration\FrankenPhpInitializer;
use PHPNomad\FrankenPhp\Integration\WorkerRunner;
use PHPNomad\Http\Interfaces\Request as RequestInterface;
use PHPNomad\Http\Interfaces\Response as ResponseInterface;
use PHPNomad\Loader\Bootstrapper;

// 1. Boot once.
$container = new Container();

(new Bootstrapper(
    $container,
    new CoreInitializer(),
    new AppInitializer(),
    // Load the platform last, so its Request and Response bindings win.
    new FrankenPhpInitializer(
        fn() => Request::fromGlobals(),
        fn() => new Response()
    )
))->load();

// 2. One-time setup. The handler runs on every request, so anything added
//    inside it is added again on every request.
$rest = $container->get(RestStrategy::class);
$rest->addGlobalMiddleware('/', $container->get(RateLimitMiddleware::class));

// 3. Serve.
(new WorkerRunner($container))->run(
    function (RequestInterface $request, ResponseInterface $response) use ($rest): void {
        $result = $rest->dispatch();
        $result->setHeader('X-Content-Type-Options', 'nosniff');
        $result->send();
    }
);
```

`FrankenPhpInitializer` must be the last initializer. The container uses the last binding for a type, so the
pass-through `Request` and `Response` must come after any binding your app makes. An object that an earlier initializer
builds during its own `load()` keeps whatever `Response` existed at that time, so do not resolve controllers during
boot.

The handler receives your app's own Request and Response for the current request. Most handlers only dispatch and send.

### Move an existing front controller to this shape

Before you start, make sure that your app boots in a single file that ends by sending a response.

1. Move the app boot to the top of the file, above the runner.
2. Move all work that must happen once out of the request path and into the one-time setup. `addGlobalMiddleware()` is
   one example.
3. Move all per-request work into the handler. Cross-origin (CORS) headers and security headers are examples.
4. Remove each `exit` call from the request path. In worker mode, `exit` stops the worker, and FrankenPHP must boot a
   new one.
5. Remove each raw `header()` and `http_response_code()` call from the request path. Set headers and the status on the
   Response instead.
6. Start the server and send several different requests at the same time. Each response must carry only its own status,
   headers and body.

### REST strategies take the current request from the container

A REST strategy that builds its own Request with `fromGlobals()` during dispatch creates a second Request object. Any
middleware that sets a user or a parameter on that object does not reach classes that inject `Request`. Resolve the
`PHPNomad\Http\Interfaces\Request` binding from the container instead. Keep a fallback that builds from globals when no
binding exists, so the strategy still works in apps that do not load the integration.

## What happens on each request

For each request, `WorkerRunner` does these steps in order:

1. It starts a new current Request and Response. It builds them with the two callables you gave `FrankenPhpInitializer`.
2. It fires the package's `RequestStarted` event. The package's listener calls `Resetter::reset()`, which resets every
   built object that implements `CanReset`.
3. It calls your handler with your app's own Request and Response for this request.
4. It ends the request, drops the current pair, and runs `gc_collect_cycles()`.

If the handler throws, the runner logs the error through the bound `LoggerStrategy`, or through `error_log()` when no
logger is bound. It sends a bare 500 response when no headers went out yet. Then it serves the next request. The runner
catches errors in classic mode too, so an app that relied on a global exception handler sees those errors through
`LoggerStrategy` instead.

Before the first request, the runner checks the wiring. It refuses to start if `Request` or `Response` resolves to
something other than the pass-through classes, or if no `Resetter` is bound. Either problem would let one request's
state reach another. A wrong load order therefore fails at boot, not as a leaked header in production.

## Your app's Request and Response

The package does not know your concrete classes. You give `FrankenPhpInitializer` two callables. The first builds your
Request for the request that just started. The second builds an empty Response. FrankenPHP refreshes `$_SERVER`, `$_GET`,
`$_POST` and `php://input` for each request in worker mode, so a `fromGlobals()` constructor works.

The package binds `PassThroughRequest` to `PHPNomad\Http\Interfaces\Request` and `PassThroughResponse` to
`PHPNomad\Http\Interfaces\Response`. Every class that injects those interfaces gets the pass-through object, and each
call on it reaches the object for the request in progress. This is why a controller can keep injecting `Response` in
its constructor.

- **Extra methods.** Calls to public methods that your class has beyond the interface, such as `send()` or `setUser()`,
  reach the current object through `__call()`.
- **Clones.** `clone $response` returns an independent copy. The copy starts from the current Response and then keeps
  its own state, as a clone does in classic mode. The copy is only as deep as your class's own clone, so a Response that
  wraps another object needs its own `__clone()`.
- **Extra types.** To bind the pass-through objects to more types, pass them as the third and fourth arguments. Each type
  must be an interface or class that the pass-through object already is. For an app interface that extends PHPNomad's
  `Response`, extend `PassThroughResponse`, implement your interface, and pass your subclass as the sixth argument.

```php
use PHPNomad\FrankenPhp\Integration\Http\PassThroughRequest;

new FrankenPhpInitializer(
    fn() => Request::fromGlobals(),
    fn() => new Response(),
    [],
    [SendableResponse::class],
    PassThroughRequest::class,
    SendablePassThroughResponse::class
);
```

Code that types against your concrete Response class cannot receive the pass-through object. Type it against the
interface instead.

## Caddyfile

FrankenPHP reads its server settings from a Caddyfile. The `worker` block tells it which file to run as a worker and how
many threads run it.

```caddyfile
{
	auto_https off
	admin off

	frankenphp {
		num_threads {$NUM_THREADS:8}
	}
}

:{$PORT:8080} {
	root * /app/public

	# Answer health checks without PHP.
	respond /healthz "ok" 200

	php_server {
		try_files {path} worker.php
		worker {
			file /app/public/worker.php
			num {$NUM_THREADS:8}
			match *
			env MAX_REQUESTS {$MAX_REQUESTS:500}
		}
	}
}
```

- `num_threads` is the total number of PHP threads. Each worker thread boots its own copy of the app, so memory grows
  with this number.
- `num` is how many threads run the worker. Keep it equal to `num_threads` unless some requests must stay in classic
  mode.
- `match *` sends every request that is not a static file to the worker.
- `env MAX_REQUESTS` sets how many requests one worker serves before it restarts.

`auto_https off` fits hosts that end TLS in front of the container. Remove it if FrankenPHP must serve TLS itself.

## Dockerfile

The official `dunglas/frankenphp` image includes PHP and opcache. Add the extensions your service needs.

```dockerfile
FROM dunglas/frankenphp:1-php8.2-bookworm

RUN install-php-extensions mysqli pdo_mysql pcntl zip

RUN cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
COPY php.ini $PHP_INI_DIR/conf.d/zz-app.ini

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --no-autoloader --prefer-dist --no-interaction

COPY . .
RUN composer dump-autoload --no-dev --optimize --classmap-authoritative

COPY Caddyfile /etc/frankenphp/Caddyfile

ENV PORT=8080 \
    NUM_THREADS=8 \
    MAX_REQUESTS=500

EXPOSE 8080

CMD ["frankenphp", "run", "--config", "/etc/frankenphp/Caddyfile", "--adapter", "caddyfile"]
```

The image ships only the `php.ini` templates, so the `cp` line turns on the production settings. Without it, PHP runs on
its compiled defaults, and a stray notice can end up in a JSON response body. The app's own `php.ini` holds the
settings below.

```ini
opcache.enable = 1
opcache.memory_consumption = 128
opcache.interned_strings_buffer = 16
opcache.max_accelerated_files = 10000
; Code never changes inside a running container, so skip file checks.
opcache.validate_timestamps = 0

; Keeps $_ENV filled with the container's environment.
variables_order = "EGPCS"

memory_limit = 256M
expose_php = Off
display_errors = Off
log_errors = On
```

The production template sets `variables_order` to `GPCS`, which leaves `$_ENV` empty. The `EGPCS` line puts the
environment back for code that reads configuration from `$_ENV`.

Background queue workers and CLI commands keep running as plain `php` processes from the same image. FrankenPHP worker
mode applies only to HTTP requests.

The package repository has the full [example files](https://github.com/phpnomad/frankenphp-integration/tree/main/examples).

## Restart after a set number of requests

A worker stops after it serves `MAX_REQUESTS` requests, and FrankenPHP starts a fresh worker in its place. This limits
slow memory growth. The runner reads `MAX_REQUESTS` from the server variables, which the Caddyfile `env` line sets, or
from the process environment. The default is 500. Set `0` for no limit.

To set the value in code, pass a `WorkerSettings` object as the second argument to `WorkerRunner`:

```php
use PHPNomad\FrankenPhp\Integration\WorkerSettings;

(new WorkerRunner($container, new WorkerSettings(1000)))->run($handler);
```

Set the thread count and the request limit from the service's measured memory. Each worker thread boots its own copy
of the app, and each restart costs one full boot.

## Classic mode, php-fpm and WordPress

When the entry file runs outside FrankenPHP worker mode, `WorkerRunner` serves exactly one request and returns. The same
file works under php-fpm and classic FrankenPHP with no change. The pass-through objects still work, and they forward to
the one Request and Response of that request.

Code that runs outside the runner, such as a CLI command that loads the same initializers, can still use the
pass-through objects. The package starts a request the first time something reads them.

WordPress plugins do not load this package, so nothing changes for them. Runtimes that start each request in a fresh
process never call `reset()`, so `CanReset` costs nothing there.

## Limits

- **One request per thread.** The package keeps one current Request and Response per thread. FrankenPHP runs one
  request per thread at a time, so this is correct today. A runtime that runs several requests in one thread at once
  needs a different `CurrentRequestStore`.
- **No WordPress worker mode.** WordPress keeps request state in globals, and FrankenPHP documents it in classic mode
  only.
- **Static state is not reset.** The reset reaches only objects in the container. Static properties, static variables in
  functions and globals keep their values across requests. See
  [Static and Global State](/core-concepts/runtime/static-and-global-state).
- **Long-lived connections.** A database connection opened at boot lives as long as the worker. The integration that
  owns the connection checks it and reconnects through `CanReset`.
- **Streams hold a thread.** A server-sent event stream keeps its worker thread busy until it closes. Size the thread
  count for it.
- **Third-party state.** A library can keep state that PHPNomad does not see. When a leak shows up in a library, fix it
  in the integration that owns that library, as `phpnomad/sentry-integration` does for Sentry breadcrumbs.
