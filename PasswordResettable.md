# HasPasswordChangeCount.HasRequestResetPasswordContext.ResetPasswordContext.PasswordResettable

``` swift
public protocol PasswordResettable: HasPassword, HasPasswordChangeCount, JWTAuthenticatable, Model
```

## Inheritance

`HasPassword`, `JWTAuthenticatable`, `Model`, [`HasPasswordChangeCount`](HasPasswordChangeCount)

## Requirements

## ModelPayloadType

``` swift
public protocol ModelPayloadType: ExpireableSubjectPayload, HasPasswordChangeCount
```

## expirationPeriod(for:)

``` swift
static func expirationPeriod(for context: Context) -> TimeInterval
```

## find(by:on:)

``` swift
public static func find(by payload: RequestReset, on connection: DatabaseConnectable) -> Future<Self?>
```

## makePayload(expirationTime:on:)

``` swift
public func makePayload(expirationTime: Date, on container: Container) -> Future<JWTPayload>
```
