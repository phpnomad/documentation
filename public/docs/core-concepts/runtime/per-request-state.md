# Per-Request State and Resetting

Some objects remember something about the request in progress: the current tenant, the signed-in user, an access scope,
or a list of things already seen. PHPNomad calls this per-request state. In a runtime that serves many requests from one
process, such as [FrankenPHP worker mode](/core-concepts/runtime/frankenphp-worker-mode), the container keeps these
objects across requests. Each one must clear its per-request state before the next request starts.

Two interfaces in `phpnomad/di` handle this. An object that keeps per-request state implements `CanReset`. The container
implements `Resetter`, and the platform integration calls it before each request.

## The CanReset contract

```php
namespace PHPNomad\Di\Interfaces;

interface CanReset
{
    public function reset(): void;
}
```

`reset()` clears the state that belongs to one request. It must leave the object ready for the next request. It must
keep anything that is safe to share across requests, such as configuration and injected services.

## The Resetter contract

```php
namespace PHPNomad\Di\Interfaces;

interface Resetter
{
    public function reset(): void;
}
```

`Resetter::reset()` calls `reset()` on every built object that implements `CanReset`. Both interfaces ship in
`phpnomad/di` 2.1 and later.

## How the container resets objects

`PHPNomad\Di\Container\Container` in `phpnomad/di-container` 1.2 and later implements `Resetter`. When something calls
`$container->reset()`, the container does these things:

- It visits only the objects it has already built. It never builds an object just to reset it.
- It calls `reset()` on each of those objects that implements `CanReset`.
- It resets an object once, even when the object is bound under several abstracts.
- It skips itself.
- It leaves every binding as it is. The container does not change after setup.

`CoreInitializer` in `phpnomad/core` 3.1 and later binds `Resetter` to the container, and `FrankenPhpInitializer` does
the same. Any class can then ask for `Resetter` without knowing which container the app uses.

## Who calls reset()

The platform integration calls it, not your app. In FrankenPHP worker mode, `WorkerRunner` fires the package's own
`RequestStarted` event at the start of each request, and the package's listener calls `Resetter::reset()`. The reset
runs first, before the runner builds the new Request and Response. A request factory therefore never reads the previous
request's state from a resettable object. Every resettable object is clear before your handler runs.

Runtimes that start each request in a fresh process, such as php-fpm, classic FrankenPHP and WordPress, never call
`reset()`. A class that implements `CanReset` behaves the same there as it did before.

## Write a resettable holder

A holder is an object whose job is to remember one piece of request data so that other classes can read it. Let the
container build it, inject it where you need it, and implement `CanReset`.

```php
<?php

use PHPNomad\Di\Interfaces\CanReset;

final class TenantContextProvider implements CanReset
{
    private ?int $orgId = null;

    public function __construct(private TenantSettings $settings)
    {
    }

    public function setOrgId(int $orgId): void
    {
        $this->orgId = $orgId;
    }

    public function getOrgId(): ?int
    {
        return $this->orgId;
    }

    public function reset(): void
    {
        // Clear only the per-request value. The injected settings stay.
        $this->orgId = null;
    }
}
```

Follow these rules when you write `reset()`:

- Clear every property that one request writes.
- Keep configuration and injected services.
- Keep `reset()` fast. It runs before every request, for every built object that implements `CanReset`.
- Do not build other objects or resolve anything from the container in `reset()`.
- Clear derived state too. If the holder caches a value computed from the request data, such as an access scope,
  clear the cache with the data.

If your app already has a method that clears the holder, for example one that a queue worker calls between jobs, call
it from `reset()`.

### Move static state into a holder

The container cannot reach a static property, so no reset clears it. Move the value into an object that the container
manages.

Before:

```php
final class AuthContext
{
    private static ?string $token = null;

    public static function set(string $token): void
    {
        self::$token = $token;
    }

    public static function get(): ?string
    {
        return self::$token;
    }
}
```

After:

```php
use PHPNomad\Di\Interfaces\CanReset;

final class AuthContext implements CanReset
{
    private ?string $token = null;

    public function set(string $token): void
    {
        $this->token = $token;
    }

    public function get(): ?string
    {
        return $this->token;
    }

    public function reset(): void
    {
        $this->token = null;
    }
}
```

Then replace each `AuthContext::get()` call with an injected `AuthContext`. The
[PHPStan runtime-state rules](/core-concepts/runtime/static-and-global-state#the-phpstan-rules) find the static
properties that need this change.

### In-memory caches

An object that caches values in a property for speed needs a decision. If the cached values depend on the request, such
as the current user's permissions, clear the cache in `reset()`. If the values are the same for every request, such as
a parsed schema or a config lookup, the cache can stay across requests. Give it a size limit or a fixed set of keys, so
that it cannot grow for the whole life of the worker. Write down which choice you made in the class.

### Test the reset

Test that a second request starts clean. Set the value, call `reset()`, and check that the value is gone.

```php
public function testResetClearsTheOrgId(): void
{
    $provider = new TenantContextProvider(new TenantSettings());
    $provider->setOrgId(42);

    $provider->reset();

    $this->assertNull($provider->getOrgId());
}
```

## Integrations that reset themselves

These packages implement `CanReset` for the long-lived state they own. Update to these versions before you run a
service in worker mode.

| Package | Version | Class | What `reset()` does |
| --- | --- | --- | --- |
| `phpnomad/mysql-integration` | 1.4.0 | `PdoConnection` | Runs `SELECT 1`. Reopens the connection with its original config if the server dropped it. Rolls back an open transaction. |
| `phpnomad/sqlite-integration` | 1.1.0 | `Connection` | Runs `SELECT 1`. Rolls back an open transaction. Reopens the connection from the same DSN if it no longer answers. |
| `phpnomad/safemysql-integration` | 1.2.1 | `SafeMySqlDatabaseStrategy`, `SafeMySqlCoordinatedDatabaseStrategy` | Checks the connection and any open transaction. Reconnects or rolls back as needed. Clears the query log that SafeMySQL keeps. |
| `phpnomad/sentry-integration` | 1.1.0 | `DsnConfiguredHub` | Pops any scope a request left pushed. Clears breadcrumbs, tags, user, extra data and contexts. Keeps the client and DSN. |

Some of these need the original connection settings to reconnect:

- `SafeMySqlDatabaseStrategy` reopens a dropped connection only when you construct it with the options array you gave
  SafeMySQL: `new SafeMySqlDatabaseStrategy($db, $options, $logger)`. Pass the options where your app binds the
  strategy. Version 1.2.1 reopens the connection inside the same SafeMySQL object, so every holder, including
  `SafeMySqlAtomicOperationStrategy`, uses the new connection.
- A `PdoConnection` built with `PdoConnection::fromPdo()` wraps a PDO that your app owns. It has no config to reopen
  with, so the next query after a drop fails with the driver's error.
- A reopened SQLite in-memory database comes back empty. Use a file DSN for data you need to keep.

Pass a `LoggerStrategy` to these classes to get a warning when `reset()` reconnects or rolls back a transaction. Each
package README gives the constructor argument.

The pass-through `Request` and `Response` in `phpnomad/frankenphp-integration` need no reset. They always forward to the
pair for the request in progress.
