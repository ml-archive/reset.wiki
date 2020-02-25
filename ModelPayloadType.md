# HasPasswordChangeCount.HasRequestResetPasswordContext.ResetPasswordContext.PasswordResettable.PasswordResettable.PasswordResettable.PasswordResettable.ModelPayloadType

``` swift
public protocol ModelPayloadType: ExpireableSubjectPayload, HasPasswordChangeCount
```

## Inheritance

`ExpireableSubjectPayload`, [`HasPasswordChangeCount`](HasPasswordChangeCount)

## Conforming Types

[`HasPasswordChangeCount.HasRequestResetPasswordContext.ResetPasswordContext.PasswordResettable.PasswordResettable.PasswordResettable.PasswordResettable.ModelPayloadType.ModelPayload`](HasPasswordChangeCount_HasRequestResetPasswordContext_ResetPasswordContext_PasswordResettable_PasswordResettable_PasswordResettable_PasswordResettable_ModelPayloadType_ModelPayload)

## Requirements

## ModelPayload

``` swift
public struct ModelPayload<U: Model>: ModelPayloadType where U: HasPasswordChangeCount, U.ID: LosslessStringConvertible
```

## PayloadModel

``` swift
associatedtype PayloadModel
```

## init(expirationTime:model:)

``` swift
init(expirationTime: Date, model: PayloadModel) throws
```
