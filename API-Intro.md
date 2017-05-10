## Introduction

GrabThai exposes a REST API with JSON payloads.

The base path is https://grabthai.vhord.co.uk/api/v1/RESOURCE_PATH.


### Authentication

The API is authenticated using the HTTP Header "Authorization".
The value for the field should be "Basic AUTH_TOKEN". The `AUTH_TOKEN` bit is the encoded base64 hash of the following string: `base64("name:token")`. Ask the developer to give you name and token. If you are logged in as customer, you should use the customer's name:token credentials which are returned when you signin or signup.


### Checking call success

When making _any api call_ the HTTP response code should always be checked. We need to make sure it’s a 2xx; a 4xx is an error (like validation or integration error) - usually include a field with details about the error; a 5xx is obviously an error as well.

Sample error response: { messages: ['Customer cannot be blank', 'Venue cannot be blank'] }