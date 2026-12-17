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

The package is not on Packagist yet. Packagist registration is pending. Until it is registered, add the GitHub
repository to the `repositories` list in your service's `composer.json`, and then require the package:

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/phpnomad/frankenphp-integration"
        }
    ],
    "require": {
        "phpnomad/frankenphp-integration": "^1.1"
    }
}
```

Run `composer update phpnomad/frankenphp-integration` to install it. Version 1.0.1 is the first version that this page
describes. The age limit and the stop check below need version 1.1.0. After the package is on Packagist, remove the `repositories` entry and run `composer require
phpnomad/frankenphp-integration`.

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
boot. [Rules for worker mode](#rules-for-worker-mode) lists everything that the boot must avoid.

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
binding exists, so the strategy still works in apps that do not load the integration. The
`phpnomad.runtime.requestFromGlobals` PHPStan rule reports that fallback, so add an ignore on that line with this
reason.

The same rule applies to the `Response`. PHPNomad's loader builds the REST strategy while it boots, when it registers an
initializer's controllers. That happens before `FrankenPhpInitializer` loads. A strategy that takes `Response` in its
constructor therefore holds your app's own Response object for the life of the worker, not the pass-through object. Every
404, 405 and error response that the strategy writes then goes into that one object. The first request's headers come
back on every later error response. The runner's start-up checks cannot see this, because they cannot list the objects
the container has already built.

Resolve both objects from the container when the strategy dispatches:

```php
use PHPNomad\Di\Interfaces\InstanceProvider;
use PHPNomad\Http\Interfaces\Request;
use PHPNomad\Http\Interfaces\Response;

class RestStrategy
{
    public function __construct(private InstanceProvider $container)
    {
    }

    public function dispatch(): Response
    {
        // Resolved per request. The pass-through objects answer for the request in progress.
        $request = $this->container->get(Request::class);
        $response = $this->container->get(Response::class);

        // Route, run middleware and controllers, and write 404, 405 and error responses to $response.
        return $response;
    }
}
```

Service Kernel v0.2.0 does this in its own `RestStrategy`. Use it as the pattern. Check any other object that the boot
builds and that holds a Request or Response, such as a middleware or an error handler, for the same problem.

## What happens on each request

For each request, `WorkerRunner` does these steps in order:

1. It fires the package's `RequestStarted` event. The package's listener calls `Resetter::reset()`, which resets every
   built object that implements `CanReset`. The reset comes first, so your request factories never read the previous
   request's state.
2. It starts a new current Request and Response. It builds them with the two callables you gave `FrankenPhpInitializer`.
3. It calls your handler with your app's own Request and Response for this request.
4. It ends the request and drops the current pair.
5. It runs `gc_collect_cycles()`.

## Errors

The runner writes every failure to the PHP error log with its full stack trace. It also passes the exception to the
bound `LoggerStrategy`, when the app binds one. The error log always gets the entry, because a bound logger does not
always write anywhere. The `Logger` in `phpnomad/core`, for example, only broadcasts an `ItemLogged` event. An exception
from a destructor between requests, during `gc_collect_cycles()` or when the request's objects are dropped, is reported
the same way.

What happens next depends on the mode.

- **Worker mode.** The runner sends a bare 500 response when no headers went out yet. It calls your error callback, if
  you gave one. Then it serves the next request. The worker keeps running.
- **Single-request mode** (php-fpm, classic FrankenPHP and the CLI). The runner ends the request and then rethrows the
  exception. PHP handles it as it does for a plain front controller. It logs the error, calls the handler that
  `set_exception_handler()` set, sends the 500, and sets the exit status. The error log holds two entries for the
  failure, the runner's and PHP's.

In worker mode, `set_exception_handler()` does not fire until the worker script ends. To reach the same handler, pass an
error callback as the fourth argument of `WorkerRunner`:

```php
(new WorkerRunner(
    $container,
    null,
    null,
    fn(Throwable $e) => $reporter->report($e)
))->run($handler);
```

The second argument is the optional `WorkerSettings` and the third is the optional `RequestLoop`. Pass `null` to keep
the defaults. The runner calls the error callback in worker mode only, after it writes the error log entry and calls the
logger.

## Start-up checks

Before the first request, the runner checks the wiring that it can see. It refuses to start, and throws a
`WorkerConfigurationException`, in these cases:

- `Request`, `Response`, or an extra type that you passed to `FrankenPhpInitializer` resolves to something other than the
  pass-through object. A later initializer that binds one of them again causes this.
- Your concrete Request or Response implements an app interface that extends PHPNomad's `Request` or `Response`, the
  container resolves that interface, and you did not pass it as an extra type.
- A factory callable returns the same object on two calls. The runner calls each factory twice to find out.
- No `Resetter` is bound.

A wrong load order therefore fails at boot, not as a leaked header in production. The checks prove only that these types
resolve to the pass-through objects now. They cannot see objects that the container built before `FrankenPhpInitializer`
loaded, or classes that inject your concrete Request or Response class. The rules below cover those cases.

## Rules for worker mode

Follow these rules. If you break one, the worker shares one object across requests, and the start-up checks cannot
always see it.

1. **The two factory callables build new objects on every call.** Write `fn() => new Response()`. Never write
   `fn() => $container->get(Response::class)`, because the container returns the same object every time.
2. **Pass every app interface that your concrete Request or Response is bound under as an extra abstract.** If your
   app binds its Response to both `Response` and `SendableResponse`, pass `SendableResponse` to
   `FrankenPhpInitializer`, with a pass-through subclass that implements it. The runner detects this case when the
   interface extends PHPNomad's `Request` or `Response`.
3. **No class may inject your concrete Request or Response class.** The container builds one instance of the concrete
   class and gives it to every class that asks, across all requests. Type the dependency against the interface. The
   runner cannot detect this, but the `phpnomad.runtime.concreteHttpMessage` PHPStan rule can.
4. **Nothing built at boot may keep the Request or Response from its constructor.** An object that the container builds
   before `FrankenPhpInitializer` loads keeps your app's own Response for the life of the worker. A REST strategy is the
   common case, and a middleware is another. See
   [REST strategies take the current request from the container](#rest-strategies-take-the-current-request-from-the-container).
   Resolve the objects from the container when you dispatch, or take them as method arguments. The runner cannot detect
   this, because a PHPNomad container has no public way to list the objects it has built. The
   `phpnomad.runtime.capturedHttpMessage` PHPStan rule reports it.

[Slips That Worker Mode Exposes](/core-concepts/runtime/worker-mode-slips) lists the other mistakes a worker exposes and
the PHPStan rules that catch them.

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

### Security headers in the Caddyfile

If the Caddyfile and your PHP code both set a security header, every response carries it twice, as in
`X-Frame-Options: DENY, DENY`. Set the header in Caddy with the `?` form, which fills it only when PHP did not set it:

```caddyfile
header ?X-Frame-Options DENY
header ?X-Content-Type-Options nosniff
```

A repeated header with the same value is also what a leaked Response looks like, so do not hide the duplicate. Fix it
here. The [leak check below](#testing-a-service-in-worker-mode) fails on a repeated header.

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

## Restart after a set number of requests or seconds

A worker stops after it serves `MAX_REQUESTS` requests, and FrankenPHP starts a fresh worker in its place. This limits
slow memory growth. The runner reads `MAX_REQUESTS` from the server variables, which the Caddyfile `env` line sets, or
from the process environment. The default is 500. Set `0` for no limit.

A worker can also stop when it gets old. Set `WORKER_MAX_AGE` to a number of seconds. After each request, the runner
compares the worker's age with the limit and stops once the age reaches it. The default is `0`, which means no age
limit. Set it when the app reads config or secrets at boot and must pick up a change, such as a rotated signing secret.
A worker keeps what it read at boot, so without an age limit it keeps the old value until it reaches `MAX_REQUESTS`.

The runner never interrupts a request, so an idle worker cannot stop on its own. A worker that passes its age limit
while idle serves one more request with the old values and then stops. When both limits are set, the first one a
worker reaches ends it.

To set the values in code, pass a `WorkerSettings` object as the second argument to `WorkerRunner`. The first number
is the request limit and the second is the age limit in seconds:

```php
use PHPNomad\FrankenPhp\Integration\WorkerSettings;

(new WorkerRunner($container, new WorkerSettings(1000, 300)))->run($handler);
```

For a signal of your own, such as a config file that changed on disk, pass a `callable(): bool` as the third
argument. The runner calls it after each request and stops the worker when it returns `true`. Keep the check cheap,
because it runs once per request. If it throws, the runner logs the error and keeps the worker running.

```php
$configFile = '/app/config/fleet.json';
$bootTime = filemtime($configFile);

$settings = new WorkerSettings(500, 300, function () use ($configFile, $bootTime): bool {
    clearstatcache(true, $configFile);

    return filemtime($configFile) !== $bootTime;
});

(new WorkerRunner($container, $settings))->run($handler);
```

Set the thread count and the limits from the service's measured memory. Each worker thread boots its own copy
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
  owns the connection checks it and reconnects through `CanReset`. See
  [Database connections](#database-connections) below.
- **Streams hold a thread.** A server-sent event stream keeps its worker thread busy until it closes. Size the thread
  count for it.
- **Third-party state.** A library can keep state that PHPNomad does not see. When a leak shows up in a library, fix it
  in the integration that owns that library, as `phpnomad/sentry-integration` does for Sentry breadcrumbs.

## Database connections

A connection opened at boot can drop while the worker idles. The database integrations check the connection in
`reset()` and reopen it. `phpnomad/safemysql-integration` 1.2.1 and later reopens a dropped connection inside the same
`SafeMySQL` object, so every holder of that object sees the new connection. This includes
`SafeMySqlAtomicOperationStrategy`, which follows the reconnect without any change.

The strategy can reopen the connection only when you give it the options that you gave SafeMySQL. Pass them where your
service binds the strategy:

```php
new SafeMySqlDatabaseStrategy($db, $options, $logger)
```

Without the options, a dropped connection stays dropped, and the next query fails. Require
`phpnomad/safemysql-integration` `^1.2.1`. Version 1.2.0 has a dead-connection bug that 1.2.1 fixes. The
[list of integrations that reset themselves](/core-concepts/runtime/per-request-state#integrations-that-reset-themselves)
gives the other packages.

## Testing a service in worker mode

A service that passes its unit tests can still leak in worker mode, because a unit test builds a fresh app for each
test. Test the real worker. Start the service with its worker entry file and its Caddyfile, send many requests at the
same time, and check that each response carries only what its own request caused.

### Write the leak check

Interleave callers that differ in ways a leak would show. Use at least two callers with different permissions, and mix
in the responses that the framework writes itself:

- A request from caller A with its own token, and a request from caller B with a different token. Check that B never
  sees A's identity, scope or data.
- A request to a route that does not exist, and a request to a route with the wrong method. They give a 404 and a 405.
- A request that makes a controller throw. It gives a 500.
- Requests that set a header with a value unique to that request, such as `X-Request-Tag: 48213`.

Send them in random order at about 8 requests at a time, over keep-alive connections, for at least 2,000 requests.
For each response, compare the status, the body and the headers with what that one request should produce. A header
from another request, or a body that names another caller, fails the check.

The 404, 405 and 500 responses are the ones to watch. The loader builds the REST strategy at boot, and a strategy that
kept the app's Response writes those three responses into one shared object. If the check sends only requests that
succeed, it can pass while a leak is present.

### Count the headers

Count each header on each response. Every header must appear exactly once.

```python
def check_headers(response):
    seen = {}
    for name, value in response.getheaders():
        seen.setdefault(name.lower(), []).append(value)
    return [f"{name} appeared {len(values)} times"
            for name, values in seen.items()
            if len(values) > 1 and name not in ('set-cookie',)]
```

A repeated header with the same value is what a leaked Response looks like. The leaked object adds the same header
again on each request that reuses it. A Caddyfile that sets a header PHP also sets gives the same symptom, so fix that
first, as the [security headers note](#security-headers-in-the-caddyfile) describes. In a baseline run on php-fpm, you
can allow a count of 2 for a header that the web server's own config adds. In worker mode, allow none.

### Run a negative control

A check that has never failed has not shown that it can see a leak. Run the same check against a worker that leaks on
purpose, and confirm that it fails.

Build one Request and one Response when the worker boots. Bind them as plain singletons, with no pass-through object
and no reset. Serve requests without `FrankenPhpInitializer`:

```php
<?php
// control-worker.php: keep this file outside the repository.

require __DIR__ . '/../vendor/autoload.php';

use App\AppInitializer;
use PHPNomad\Core\Bootstrap\CoreInitializer;
use PHPNomad\Di\Container\Container;
use PHPNomad\Http\Interfaces\Request;
use PHPNomad\Http\Interfaces\Response;
use PHPNomad\Loader\Bootstrapper;

$container = new Container();

(new Bootstrapper($container, new CoreInitializer(), new AppInitializer()))->load();

// One pair, built once at boot and shared by every request.
$sharedRequest = App\Http\Request::fromGlobals();
$sharedResponse = new App\Http\Response();
$container->bindFactory(Request::class, fn() => $sharedRequest);
$container->bindFactory(Response::class, fn() => $sharedResponse);

$rest = $container->get(App\Rest\RestStrategy::class);

while (frankenphp_handle_request(function () use ($rest): void {
    $result = $rest->dispatch();
    $result->setHeader('X-Frame-Options', 'DENY');
    $result->send();
})) {
    gc_collect_cycles();
}
```

Point the Caddyfile `worker` block at this file and run the same leak check with the same routes. The run must fail.
You should see repeated headers and bodies that belong to other requests.

Do not make the control by leaving out the pass-through binding. Without a binding, the REST strategy falls back to
building a fresh Request from globals and uses its own Response. Nothing leaks, every check passes, and the control
proves nothing. If you cannot make the control fail, the leak check cannot see a leak, so fix the check before you trust
a pass.

The package's own [smoke test](https://github.com/phpnomad/frankenphp-integration/tree/main/tests/Smoke) shows the same
shape with a Python script. It runs a small app in real FrankenPHP, and its `negative` mode must report failures.
