# ResetConfig

``` swift
public struct ResetConfig<U: JWTAuthenticatable & PasswordResettable>: Service
```

## Inheritance

`Service`

## Initializers

## init(name:baseURL:endpoints:signer:responses:controller:)

Creates a new PasswordReset configuration.

``` swift
public init(name: String, baseURL: String, endpoints: ResetEndpoints = .default, signer: JWTSigner, responses: ResetResponses<U> = .default, controller: ResetControllerType = ResetController<U>())
```

### Parameters

  - name: the name of your project.
  - baseURL: the base url of your project. Used for generating reset password links.
  - endpoints: determines the endpoints for the routes
  - signer: signer and expiration period for password reset tokens.
  - responses: contains the responses to be returned when requesting the endpoints.
  - controller: contains logic for handling the reset password flow.

## Properties

## baseURL

``` swift
let baseURL: String
```

## controller

``` swift
let controller: ResetControllerType
```

## endpoints

``` swift
let endpoints: ResetEndpoints
```

## name

``` swift
let name: String
```

## responses

``` swift
let responses: ResetResponses<U>
```

## signer

``` swift
let signer: JWTSigner
```

## Methods

## extractVerifiedPayload(from:)

``` swift
func extractVerifiedPayload(from token: String) throws -> U.JWTPayload
```

## reset(\_:context:on:)

``` swift
func reset<T: PasswordResettable>(_ object: T, context: T.Context, on req: Request) throws -> Future<Void>
```
