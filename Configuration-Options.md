Thunder is highly configurable to fit your needs. This page serves as an extensive guide to what configuration options are available. If something that you wanted to configure is not available, open an issue to let us know!

- [Database](#database)
- [Email](#email)
- [Basic Authentication Keys](#basic-authentication-keys)
- [Property Validation](#property-validation)
- [Dropwizard Configuration](#dropwizard-configuration)

## Database

This configuration object is **REQUIRED**.

```yaml
database:
  endpoint:
  region:
  tableName:
```

|Name|Default|Description|
|:---:|:---:|:---:|
|endpoint|**REQUIRED**|The endpoint used to access DynamoDB.|
|region|**REQUIRED**|The AWS region that the DynamoDB table exists in.|
|tableName|**REQUIRED**|The name of the DynamoDB table.|

## Email

This configuration object is **REQUIRED**.

```yaml
email:
  enabled: true
  endpoint:
  region:
  fromAddress:
  messageOptions:
    subject:
    bodyHtmlFilePath:
    bodyTextFilePath:
    urlPlaceholderString:
    successHtmlFilePath:
```

|Name|Default|Description|
|:---:|:---:|:---:|
|enabled|true|Whether or not to enable the email verification endpoints (`/verify`)|
|endpoint|**REQUIRED IF ENABLED**|The endpoint used to access Amazon SES.|
|region|**REQUIRED IF ENABLED**|The AWS region to use SES in.|
|fromAddress|**REQUIRED IF ENABLED**|The address to send emails from.|
|messageOptions|null|See [below](#message-options). If `null`, default options are used.|

### Message Options

```yaml
messageOptions:
  subject:
  bodyHtmlFilePath:
  bodyTextFilePath:
  urlPlaceholderString:
  successHtmlFilePath:
```

|Name|Default|Description|
|:---:|:---:|:---:|
|subject|`"Account Verification"`|The subject line for the email to be sent.
|bodyHtmlFilePath|null|The path to the HTML to include in the verification email body. If `null`, then a default body is used.|
|bodyTextFilePath|null|The path to the text to include in the verification email body. If `null`, then a default body is used.|
|urlPlaceholderString|`CODEGEN-URL`|The string contained in the body files that should be replaced with a per-user account verification URL.|
|successHtml|null|The path to the HTML page to show users when they have successfully verified their email address. If `null`, then a default page is shown.|

## Basic Authentication Keys

This configuration object is **REQUIRED**.

This is a list of approved keys that can access resource methods on `/users` and `POST` `/verify`. At least one key is **REQUIRED**.

```yaml
approvedKeys:
  - application:
    secret:
```

|Name|Default|Description|
|:---:|:---:|:---:|
|application|**REQUIRED**|The name of the approved application (basic authentication username).|
|secret|**REQUIRED**|The secret of the approved application (basic authentication password).|

## Property Validation

This configuration object is **OPTIONAL**.

This is a list of additional user properties to be validated on `POST` or `PUT` calls to `/users`. The default is no validation if `properties` is not defined.

For each property, new and updated users will be validated to ensure their `properties` map includes a property with that name and type. Also, it will ensure no additional properties are defined.

```yaml
properties:
  - name:
    type:
```

|Name|Default|Description|
|:---:|:---:|:---:|
|name|**REQUIRED**|The name of the property.|
|type|**REQUIRED**|The type of the property. Supported types are: `string`, `integer`, `double`, `boolean`, `list`, and `map`. Any other type defined is treated as `Object`, meaning any object type will be allowed. Use `object` if you don't want to enforce a specific type for this property.|

## Dropwizard Configuration

In addition to the configuration options above, Dropwizard provides certain configuration options. Those can be seen [here](http://www.dropwizard.io/1.3.1/docs/manual/configuration.html).