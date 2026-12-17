# Slips That Worker Mode Exposes

Under php-fpm, PHP throws away the whole process after each request. That hides a class of mistakes, because nothing
that a request leaves behind survives long enough to hurt the next one. In
[FrankenPHP worker mode](/core-concepts/runtime/frankenphp-worker-mode) the process serves many requests, and every one
of those mistakes turns into a leak, a stale value or a dead worker.

When eleven services moved to worker mode, each kind below turned up in at least one of them, and most in several. This page shows each kind
with a short bad and good example, and names the PHPStan rule in `phpnomad/phpstan-rules` that catches it. The rules
for the first eight kinds are on by default. The last three kinds have no rule, so check them in review.

## Install the rules

1. Add the package as a development dependency:

   ```bash
   composer require --dev phpnomad/phpstan-rules:^2.3
   ```

2. Run `vendor/bin/phpstan analyse`. If your project does not use `phpstan/extension-installer`, include
   `vendor/phpnomad/phpstan-rules/extension.neon` in `phpstan.neon` first.
3. Record the existing findings in a baseline, as
   [Static and Global State](/core-concepts/runtime/static-and-global-state#adopt-the-rules-with-a-baseline) explains.
4. Clear each finding before the service runs in worker mode.

Every rule below skips the platform layer, which owns the process. By default that is any namespace with an
`Integration`, `Platform` or `WordPress` segment, and any path that matches `*-integration/*`.

## A per-request cache on a service the container keeps

A service keeps a memo in an instance array to save database reads. The container builds the service once, so in a
worker the memo outlives the request. One request's answer comes back for the next request, and the array grows for the
life of the worker. This was the most common slip. One service had 21 of them.

```php
// Bad: the memo outlives the request.
final class ParticipantLookup
{
    private array $byConversation = [];

    public function participants(int $conversationId): array
    {
        return $this->byConversation[$conversationId] ??= $this->query($conversationId);
    }
}
```

```php
// Good: the platform clears the memo before each request.
use PHPNomad\Di\Interfaces\CanReset;

final class ParticipantLookup implements CanReset
{
    private array $byConversation = [];

    public function participants(int $conversationId): array
    {
        return $this->byConversation[$conversationId] ??= $this->query($conversationId);
    }

    public function reset(): void
    {
        $this->byConversation = [];
    }
}
```

**Rule:** `phpnomad.runtime.unresettableState` reports a property that code outside the constructor writes, on a class
that does not implement `CanReset` and that the container keeps.

The rule decides that the container keeps a class when nothing outside container wiring builds it with `new`. It skips
models, events, exceptions, initializers, the `Application` class, registries and the strategies that hold them. It also
skips `readonly` properties and any property that a `finally` block puts back. Some state is meant to live for the
whole worker, such as a bounded cache of a value that is the same for every request, or a warn-once flag. Keep it, and
say why on the line that the rule reports:

```php
// @phpstan-ignore phpnomad.runtime.unresettableState (the schema is the same for every request)
$this->schema ??= $this->loader->load();
```

[In-memory caches](/core-concepts/runtime/per-request-state#in-memory-caches) explains how to choose.

## Request data in static state

A static property or a `static` variable lives for the life of the process, and no reset reaches it. A value that one
request writes is still there for the next one.

```php
// Bad: the next request sees this request's IDs.
final class PublicIds
{
    private static array $seen = [];
}
```

```php
// Good: an instance property on a container-managed CanReset object.
final class PublicIds implements CanReset
{
    private array $seen = [];

    public function reset(): void
    {
        $this->seen = [];
    }
}
```

**Rules:** `phpnomad.runtime.mutableStaticProperty` and `phpnomad.runtime.staticVariable`.
[Static and Global State](/core-concepts/runtime/static-and-global-state) covers both.

## A request built inside dispatch

A REST strategy or a controller that calls `Request::fromGlobals()` builds a second Request. Middleware that sets the
user on the Request from the container never reaches it, and the code depends on how one runtime fills PHP's globals.

```php
// Bad: a second Request that middleware never sees.
public function dispatch(): Response
{
    $request = Request::fromGlobals();
    // ...
}
```

```php
// Good: the Request the platform bound for the request in progress.
public function dispatch(): Response
{
    $request = $this->container->get(\PHPNomad\Http\Interfaces\Request::class);
    // ...
}
```

**Rules:** `phpnomad.runtime.requestFromGlobals` reports a call to `fromGlobals()` or `createFromGlobals()` inside a
class. `phpnomad.runtime.newRequest` reports `new` of a class that implements the PHPNomad `Request` interface.

A front controller or a worker entry file is where the request starts, so code outside a class may build it. A
Request class may also build itself. A strategy that keeps a `fromGlobals()` fallback for apps with no platform binding,
as [REST strategies take the current request from the container](/core-concepts/runtime/frankenphp-worker-mode#rest-strategies-take-the-current-request-from-the-container)
describes, needs an ignore with that reason.

## A Request or Response kept from the constructor

The loader builds the REST strategy while it boots, before `FrankenPhpInitializer` binds the pass-through Request and
Response. A strategy that keeps the Response from its constructor keeps your app's own Response for the life of the
worker, and every error response goes into that one object.

```php
// Bad: the boot-time Response, shared by every request.
final class RestStrategy
{
    public function __construct(private Response $response)
    {
    }
}
```

```php
// Good: resolve the Response when the strategy dispatches.
final class RestStrategy
{
    public function __construct(private InstanceProvider $container)
    {
    }

    public function dispatch(): Response
    {
        $response = $this->container->get(Response::class);
        // ...
    }
}
```

**Rule:** `phpnomad.runtime.capturedHttpMessage` reports a class that the container keeps and that stores a `Request`
or `Response` from its constructor in a property. Controllers are exempt, because the router builds them when it first
dispatches, after the platform has bound the pass-through objects. So is a class that ordinary code builds with `new`
for one request, such as a GraphQL resolver context.

The rule cannot tell when the container first builds a class. A helper that only controllers use is built at dispatch
too, so a finding on one is safe to ignore with that reason.

## A concrete Request or Response type

In a worker, the container binds the PHPNomad `Request` and `Response` interfaces to pass-through objects. A type or an
`instanceof` that names your own Response class rejects them. A controller that injects the concrete class gets one
shared instance of it, built outside the pass-through binding.

```php
// Bad: false for the pass-through Response, and a TypeError for the parameter.
if ($response instanceof ServiceResponse) {
    $response->send();
}

$addSecurityHeaders = static function (ServiceResponse $response): ServiceResponse { /* ... */ };
```

```php
// Good: depend on the interface, and reach the object underneath only when you must.
use PHPNomad\Http\Interfaces\Response;

$addSecurityHeaders = static function (Response $response): Response { /* ... */ };
```

**Rule:** `phpnomad.runtime.concreteHttpMessage` reports a parameter type, a property type or an `instanceof` that names
a class implementing `Request` or `Response`. The Request and Response classes themselves may name their own type.

## exit or die in a controller

`exit` stops the worker, not the request. FrankenPHP then starts a new worker and pays the boot cost again. A download
controller that streams a file and then calls `exit` restarts the worker on every download.

```php
// Bad: stops the worker after every download.
public function getResponse(Request $request): Response
{
    readfile($path);
    exit;
}
```

```php
// Good: return a Response that knows the body was already sent.
public function getResponse(Request $request): Response
{
    readfile($path);

    return $this->response->markStreamed();
}
```

`markStreamed()` is a method on the service's own Response class. It sets a flag, and `send()` skips the body when the
flag is set. Add the same to your Response, or check `headers_sent()` before you send.

**Rule:** `phpnomad.runtime.exit` reports `exit` and `die` inside a class. A front controller or a CLI script may exit.

## Work deferred to process shutdown

`register_shutdown_function()` runs when the process ends. Under php-fpm that is the end of the request. In a worker it
is the end of the worker, so the deferred work waits for hours or never runs. `fastcgi_finish_request()` belongs to
php-fpm alone.

```php
// Bad: in a worker, this runs when the worker stops.
register_shutdown_function(fn() => $this->flushAudit());
```

```php
// Good: queue the work in a CanReset service, and let the platform drain it after each response.
$this->deferredWork->add(fn() => $this->flushAudit());
```

**Rule:** `phpnomad.runtime.lifecycleFunction` reports `register_shutdown_function`, `fastcgi_finish_request`,
`frankenphp_finish_request` and `frankenphp_handle_request` outside the platform layer. The `lifecycleFunctions` setting
changes the list.

## Request globals in app code

`$_SERVER` and the other superglobals hold the raw request in a form that depends on the runtime. A middleware that
reads `$_SERVER['REMOTE_ADDR']` skips the Request that the platform built.

**Rules:** `phpnomad.runtime.superglobal` and `phpnomad.runtime.globalsArray`.
[Why request globals belong to the platform](/core-concepts/runtime/static-and-global-state#why-request-globals-belong-to-the-platform)
explains the fix.

## Infrastructure that cannot recover

A worker holds its database connection for hours. When the connection drops, the strategy can reopen it only if it has
the options it needs. Several services built their database strategy without them, so a dropped connection stayed
dropped.

```php
// Bad: no options, so a dropped connection stays dropped.
new SafeMySqlDatabaseStrategy($db);
```

```php
// Good: the strategy can reopen the connection with the same options.
new SafeMySqlDatabaseStrategy($db, $options, $logger);
```

The same holds for a SQLite connection that reopens without its `busy_timeout`, or a strategy that the container
autowires without the options its initializer meant to pass.

**Rule:** none. PHPStan cannot tell which optional arguments a class needs in order to recover. Check every connection
that boot opens, and read [Database connections](/core-concepts/runtime/frankenphp-worker-mode#database-connections).

## Objects built outside the container

The platform resets only what the container built. A connection or a route that the front controller builds with `new`
and hands to a service never gets `reset()`, even when it implements `CanReset`. Bind it in an initializer instead, so
the container builds it and the platform can reset it.

**Rule:** none. A `new` in ordinary code is usually a short-lived object, so `unresettableState` skips such classes.
Check objects that boot builds by hand.

## Values read once at boot

A secret or a config file read while the container builds stays the same until the worker restarts. A rotated secret
keeps the old value, and a changed config file has no effect. Read values that change at run time when you use them, or
cache them with an expiry. Set a worker age limit as
[Restart after a set number of requests or seconds](/core-concepts/runtime/frankenphp-worker-mode#restart-after-a-set-number-of-requests-or-seconds)
explains, so that no value lives longer than that limit.

**Rule:** none.
