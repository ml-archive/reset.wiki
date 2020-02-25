# ResetEndpoints

``` swift
public struct ResetEndpoints
```

## Initializers

## init(renderResetPasswordRequest:resetPasswordRequest:renderResetPassword:resetPassword:)

Endpoints to use by provider when registering routes.

``` swift
public init(renderResetPasswordRequest: String? = "/users/reset-password/request", resetPasswordRequest: String? = "/users/reset-password/request", renderResetPassword: String? = "/users/reset-password", resetPassword: String? = "/users/reset-password")
```

### Parameters

  - renderResetPasswordRequest: reset password request form endpoint (GET).
  - resetPasswordRequest: reset password request endpoint (POST).
  - renderResetPassword: reset password form endpoint (GET).
  - resetPassword: reset password endpoint (POST).

## Properties

## \`default\`

``` swift
var `default`: ResetEndpoints
```

## renderResetPassword

``` swift
let renderResetPassword: String?
```

## renderResetPasswordRequest

``` swift
let renderResetPasswordRequest: String?
```

## resetPassword

``` swift
let resetPassword: String?
```

## resetPasswordRequest

``` swift
let resetPasswordRequest: String?
```
