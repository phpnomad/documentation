# Runtimes and Request Lifetimes

A PHPNomad app can run in several PHP runtimes. The same initializers, controllers and services work in each of them.
What changes from one runtime to the next is how long a PHP process lives, and so how long the objects in the container
live.

## One request per process

Under php-fpm, classic FrankenPHP and WordPress, PHP starts every request from nothing. The front controller builds a
container, runs the [bootstrapper](/core-concepts/bootstrapping/introduction), serves one request, and then PHP throws
the whole process state away. Every object the container built lives for one request.

## Many requests per process

In [FrankenPHP worker mode](/core-concepts/runtime/frankenphp-worker-mode), PHP boots the app once per worker thread
and then serves hundreds of requests from it. The container, and every object it has built, lives across all of those
requests. The boot cost is paid once, so each request does only its own work.

PHPNomad's container builds each object the first time something asks for it and returns that same object after that.
When the process lives for many requests, an object that remembers something about one request still remembers it when
the next request starts. Three things keep that from happening:

- The platform integration gives every class a `Request` and `Response` that always answer for the request in progress.
  [Running PHPNomad in FrankenPHP Worker Mode](/core-concepts/runtime/frankenphp-worker-mode) explains how.
- Objects that keep per-request data implement `CanReset`, and the platform resets them before each request.
  [Per-Request State and Resetting](/core-concepts/runtime/per-request-state) explains the contract.
- App code keeps request data out of static properties and PHP's request globals, because no reset reaches them.
  [Static and Global State](/core-concepts/runtime/static-and-global-state) explains the rule and the PHPStan rules that
  enforce it.

[Slips That Worker Mode Exposes](/core-concepts/runtime/worker-mode-slips) lists the mistakes that break these points,
with the PHPStan rule that catches each one.

An app that follows these three points runs the same way in every runtime. In a runtime that starts each request in a
fresh process, nothing calls `reset()`, so the contracts cost nothing there.
