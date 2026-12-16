# Static and Global State

In PHPNomad, data that belongs to one request lives in an object that the container manages. If that object keeps the
data in its properties, it implements `CanReset`. The platform layer owns PHP's runtime globals, such as `$_SERVER` and
`$GLOBALS`, and turns them into objects like `Request` for the rest of the app. Business code does not keep request data
in static properties, static variables or globals.

This page explains why, and how the PHPStan rules in `phpnomad/phpstan-rules` enforce it.

## Why static state breaks

PHPNomad's container builds each object once and keeps it for the life of the PHP process. A static property also lives
for the life of the process. Under php-fpm or WordPress the process lives for one request, so neither one outlives the
request.

In a long-running runtime such as [FrankenPHP worker mode](/core-concepts/runtime/frankenphp-worker-mode), the process
serves hundreds of requests. The container can clear its own objects, because it knows every object it built and can
call [`reset()`](/core-concepts/runtime/per-request-state) on each one. Nothing knows about a static property. A value
that one request writes stays there for the next request, and the next request reads it as its own. That is how one
customer's tenant ID, token or permissions reach another customer's request.

A static variable inside a function has the same problem, because PHP keeps its value between calls for the life of
the process.

## Why request globals belong to the platform

`$_SERVER`, `$_GET`, `$_POST` and the other superglobals hold the raw request in a form that depends on the runtime.
WordPress, php-fpm and FrankenPHP each fill them their own way. The
[platform integration](/core-concepts/bootstrapping/platform-integrations) reads them and builds a `Request` for the
rest of the app. Code that reads `$_SERVER` directly ties itself to one runtime. It also skips the
`Request` that middleware has already changed, such as one with the authenticated user set on it.

Inject `PHPNomad\Http\Interfaces\Request` instead. In every runtime it answers for the request in progress.

## What is allowed

Some static state is safe, because it never holds request data:

- Constants.
- Static properties that no code writes to after their declaration.
- `static function` closures and `static fn` arrow functions. These are not static variables.
- PHPNomad facades. A facade that uses the `WithInstance` trait keeps one facade object in a static property, and
  that object holds only the container. The container lives as long as the process, so this is safe in every runtime. Keep per-request data off
  the facade and in the service it resolves.
- Any static property typed as the container, `InstanceProvider` or `Psr\Container\ContainerInterface`.
- Platform-layer code, such as a `phpnomad/*-integration` package. Keeping per-thread runtime state is that layer's job.

## The PHPStan rules

`phpnomad/phpstan-rules` 2.2 and later includes rules that find runtime state. They are on by default.

| Identifier | What it reports |
| --- | --- |
| `phpnomad.runtime.mutableStaticProperty` | A static property that code writes to outside its declaration: an assignment, an array append, `++`, `unset`, or a by-reference argument. |
| `phpnomad.runtime.staticVariable` | A `static` variable inside a function or method. |
| `phpnomad.runtime.superglobal` | A read or write of `$_SERVER`, `$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`, `$_REQUEST` or `$_SESSION` outside the platform layer. |
| `phpnomad.runtime.globalsArray` | A read or write of `$GLOBALS` outside the platform layer. |
| `phpnomad.general.globalKeyword` | The `global` keyword outside the platform layer. It honors the same exemptions as the runtime rules. |

The mutable static property rule looks at the whole code base. It reports the property's declaration, and its tip names
the first write it found, even when that write is in a different class. A property declared in a trait is checked for
each class that uses the trait.

Version 2.3 adds six rules for the mistakes that a worker exposes: instance state on a service without `CanReset`,
`exit`, a Request built inside dispatch, a Request or Response kept from a constructor, a concrete Request or Response
type, and process lifecycle functions. [Slips That Worker Mode Exposes](/core-concepts/runtime/worker-mode-slips) shows
each one with the rule that catches it. Each new rule has its own `check` setting, and the package README lists every
setting.

### Install the rules

1. Add the package as a development dependency:

   ```bash
   composer require --dev phpnomad/phpstan-rules:^2.2
   ```

2. If your project uses `phpstan/extension-installer`, go to the next section. The rules are active.
3. If your project does not use the extension installer, add the extension to `phpstan.neon`:

   ```neon
   includes:
       - vendor/phpnomad/phpstan-rules/extension.neon
   ```

To run only the runtime-state rules, include `vendor/phpnomad/phpstan-rules/runtime-state.neon` instead of
`extension.neon`.

### Adopt the rules with a baseline

An existing code base will have findings on the first run. Record them in a baseline, so that PHPStan blocks only new
ones.

1. Generate the baseline:

   ```bash
   vendor/bin/phpstan analyse --generate-baseline
   ```

   The result is a `phpstan-baseline.neon` file that lists each current finding.

2. Include the baseline in `phpstan.neon`:

   ```neon
   includes:
       - phpstan-baseline.neon
   ```

3. Commit both files.
4. Run `vendor/bin/phpstan analyse`. The run must pass with no errors.
5. Fix the findings one at a time. Remove each fixed entry from the baseline, or generate the baseline again.

Clear a service's runtime-state findings before you run it in worker mode. A finding that stays in the baseline is a
place where one request can leak into the next.

### Fix a finding

Move the state into a class and let the container build it. Implement `CanReset` so that it clears itself.

```php
use PHPNomad\Di\Interfaces\CanReset;

final class RequestContext implements CanReset
{
    private array $attributes = [];

    public function set(string $key, mixed $value): void
    {
        $this->attributes[$key] = $value;
    }

    public function get(string $key): mixed
    {
        return $this->attributes[$key] ?? null;
    }

    public function reset(): void
    {
        $this->attributes = [];
    }
}
```

Inject `RequestContext` where you used the static property. Read the current request through the `Request` interface,
not through a superglobal. [Per-Request State and Resetting](/core-concepts/runtime/per-request-state) has more examples.

To accept one finding on purpose, ignore it on the line that PHPStan reports and say why in a comment. The mutable
static property rule reports the declaration, so the comment goes above the property:

```php
final class Bootstrap
{
    // Written once at boot, before the first request. Never holds request data.
    // @phpstan-ignore phpnomad.runtime.mutableStaticProperty
    private static bool $booted = false;
}
```

### Configure the platform layer

The rules treat these as platform code by default:

- Any namespace with an `Integration`, `Platform` or `WordPress` segment.
- Any file whose path matches `*-integration/*`, which covers a `phpnomad/*-integration` package.

Change the defaults in `phpstan.neon`. All settings are optional, and the defaults are shown below.

```neon
parameters:
    phpNomadRuntimeState:
        checkMutableStaticProperties: true
        checkStaticVariables: true
        checkRequestGlobals: true
        platformNamespaces:
            - '*\Integration\*'
            - '*\Platform\*'
            - '*\WordPress\*'
        platformPaths:
            - '*-integration/*'
        exemptClasses: []
        containerTypes:
            - PHPNomad\Di\Interfaces\InstanceProvider
            - Psr\Container\ContainerInterface
```

A list that you set replaces the default list, so repeat the defaults you still want. An exempt class skips all of the
runtime-state rules and the `global` keyword rule.

The namespace patterns match a segment anywhere in the namespace. A domain module named `Platform`, such as
`App\Platform\Service\Storage`, counts as platform code, so the rules skip it. Narrow `platformNamespaces` to your real
platform namespaces when that happens.
