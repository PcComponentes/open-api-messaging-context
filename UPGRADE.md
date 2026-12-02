# Upgrades

## 1.x to 2.0
* PHP 7.4 is now a requirement.
* Namespace changed from `Pccomponentes\OpenApiMessagingContext` to `PcComponentes\OpenApiMessagingContext`.
* Replaced `behat/symfony2-extension`to `friends-of-behat/symfony-extension`

## 2.x to 3.0

- Use PHP 8 (`^8.0`), Symfony 5.x or 6.x, Behat 3.13 or later within 3.x, and `pccomponentes/ddd` 3.x or 4.x.
- The message and response validators now cache parsed AsyncAPI and OpenAPI schemas. Pass a `Symfony\Contracts\Cache\CacheInterface` implementation as the third constructor argument to `MessageValidatorOpenApiContext` and `RequestHistoryResponseValidatorOpenApiContext`, and as the second argument to `MinkResponseValidatorOpenApiContext`. Custom subclasses of `ResponseValidatorOpenApiContext` must pass the cache to the parent constructor after the root path.
- If you use a persistent cache, clear the affected entries when a schema or one of its referenced files changes. Use `Symfony\Component\Cache\Adapter\NullAdapter` to read schemas from disk on every validation.

## 3.x to 4.0

- 4.0 removes `MinkResponseValidatorOpenApiContext` and the dependencies on `friends-of-behat/mink`, `friends-of-behat/mink-browserkit-driver`, and `friends-of-behat/mink-extension`. If other tests still use Mink, declare the packages they need in your project's `require-dev`.
- Replace `MinkResponseValidatorOpenApiContext` in your Behat suite with `RequestHistoryResponseValidatorOpenApiContext`. Pass the project root, a `PcComponentes\OpenApiMessagingContext\Utils\RequestHistory` instance, and the cache adapter in that order. Record each Symfony request and response with `RequestHistory::add()` on the same instance used by the context.
- If you are upgrading from 3.0 or 3.1 and have a custom subclass of `ResponseValidatorOpenApiContext`, apply the abstract method changes introduced in 3.2. Rename `extractContentType()` and `extractContent()` to `extractResponseContentType()` and `extractResponseContent()`, respectively, and implement `extractRequestContentType(): ?string` and `extractRequestContent(): string`.

## 4.0 to 4.1

- The minimum PHP version is now 8.3.
- Use a supported Symfony release line and check the matching Behat and Symfony extension versions.

