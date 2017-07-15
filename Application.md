# Application

The `Application` class is comparable to an express app and is access via
```js
const Application = require('molti');
```

## Constructor

The constructor for the `Application` class accepts an object as the parameter

The configuration object for the constructor has many parameters found in a swagger (OpenAPI) compliant API
```js
const Application = require('molti');

// ...

const myApp = new Application({
  // ...
});
```

#### controllers

`Controller[]` defaults to `[]`


An array of `Controller`s. Each controller will be attached to this application and will be made publicly available

#### errorHandler

`function`

An express handler for handling ALL errors outputted from the application. The default error handler is:
```js
(err, req, res, next) => {
  res.status(500).send(err);
};
```
It is highly recommended that you implement a different error handler for production usage as stack traces could potentially be leaked to the client.

#### name

`string` defaults to `"No name"`

What the application is called when viewing the documentation.

#### description

`string` defaults to `"No name"`

What the application does when viewing the documentation

#### version

`string` defaults to `"0.0.0"`

What version the API is on when viewing the documentation

#### host

`string` defaults to `"localhost"`

Name of the host for the documentation

#### schemes

`string[]` defaults to `["https", "http"]`

What protocols this API listens on

#### scheme

`string` defaults to `"https"`

What is the default scheme that should be used when accessing the API

#### produces

`string` defaults to `["application/json"]`

What formats does this API produce

#### docsPath

`string` defaults to `"/docs/"`

Where the generated documentation will be accessed from

#### definitions

`object` defaults to `{}`

The json-schema compliant models that the API produces

## Instance methods

The application extends an express app within the constructor. So all of the methods available in an express application are available from a new `Application`. See [express](https://expressjs.com/en/4x/api.html)'s documentation

## Class methods

#### `Application#Controller`

Returns the `Controller` class

#### `Application#Handler`

Returns the `Handler` class

#### `Application#Parameter`

Returns the `Parameter` class

#### `Application#Response`

Returns the `Response` class
