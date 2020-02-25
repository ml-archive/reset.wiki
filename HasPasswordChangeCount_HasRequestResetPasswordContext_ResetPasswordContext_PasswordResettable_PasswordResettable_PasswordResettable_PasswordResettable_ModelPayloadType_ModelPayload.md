# HasPasswordChangeCount.HasRequestResetPasswordContext.ResetPasswordContext.PasswordResettable.PasswordResettable.PasswordResettable.PasswordResettable.ModelPayloadType.ModelPayload

``` swift
public struct ModelPayload<U: Model>: ModelPayloadType where U: HasPasswordChangeCount, U.ID: LosslessStringConvertible
```

## Inheritance

[`HasPasswordChangeCount.HasRequestResetPasswordContext.ResetPasswordContext.PasswordResettable.PasswordResettable.PasswordResettable.PasswordResettable.ModelPayloadType`](HasPasswordChangeCount_HasRequestResetPasswordContext_ResetPasswordContext_PasswordResettable_PasswordResettable_PasswordResettable_PasswordResettable_ModelPayloadType)

## Nested Type Aliases

## PayloadModel

``` swift
public typealias PayloadModel = U
```

## Initializers

## init(expirationTime:model:)

``` swift
public init(expirationTime: Date, model: U) throws
```

## Properties

## exp

``` swift
let exp: ExpirationClaim
```

## passwordChangeCount

``` swift
var passwordChangeCount: Int
```

## pcc

``` swift
let pcc: PasswordChangeCountClaim
```

## sub

``` swift
let sub: SubjectClaim
```

## Methods

## verify(using:)

``` swift
public func verify(using signer: JWTSigner) throws
```
