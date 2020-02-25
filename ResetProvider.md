# ResetProvider

``` swift
public final class ResetProvider<U: JWTAuthenticatable & PasswordResettable>
```

## Initializers

## init(configFactory:)

``` swift
public init(configFactory: @escaping (Container) throws -> ResetConfig<U>)
```

## Methods

## commands(databaseIdentifier:)

``` swift
public static func commands(databaseIdentifier: DatabaseIdentifier<U.Database>) -> [String: Command]
```

## didBoot(\_:)

``` swift
public func didBoot(_ container: Container) throws -> Future<Void>
```

## register(\_:)

``` swift
public func register(_ services: inout Services) throws
```
