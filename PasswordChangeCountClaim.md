# PasswordChangeCountClaim

Identifies the number of times a user's password has been changed

``` swift
public struct PasswordChangeCountClaim: JWTClaim
```

  - id: pcc

## Inheritance

`JWTClaim`

## Initializers

## init(value:)

See `Claim`

``` swift
public init(value: Int)
```

## Properties

## value

The number of times the password has been changed

``` swift
var value: Int
```
