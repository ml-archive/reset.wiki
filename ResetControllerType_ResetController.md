# ResetControllerType.ResetController

``` swift
open class ResetController<U: JWTAuthenticatable & PasswordResettable>: ResetControllerType
```

## Inheritance

[`ResetControllerType`](ResetControllerType)

## Initializers

## init()

``` swift
public init()
```

## Methods

## extractVerifiedPayload(from:)

``` swift
func extractVerifiedPayload(from token: String) throws -> U.JWTPayload
```

## renderResetPasswordForm(\_:)

``` swift
open func renderResetPasswordForm(_ req: Request) throws -> Future<Response>
```

## renderResetPasswordRequestForm(\_:)

``` swift
open func renderResetPasswordRequestForm(_ req: Request) throws -> Future<Response>
```

## resetPassword(\_:)

``` swift
open func resetPassword(_ req: Request) throws -> Future<Response>
```

## resetPasswordRequest(\_:)

``` swift
open func resetPasswordRequest(_ req: Request) throws -> Future<Response>
```
