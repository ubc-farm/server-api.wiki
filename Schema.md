# REST API

The REST APIs provided access to the database from the frontend application, as well as other tools that can connect to the API. All responses are in JSON format.

All api paths are under the `/api` URL, with whatever host domain is configured.

# Schema

All boolean parameters in query strings are parsed as true/false, yes/no, on/off, or 1/0. Additionally, if a boolean parameter is present without a value it will be parsed as true. JSON data must use literal true/false values.

Payload data is parsed based on the `Content-Type` header. Unless specified otherwise, POST and PATCH requests will take JSON with header `Content-Type: application/json`. Form data with the `application/x-www-form-urlencoded` type should work as well, but hasn't been tested yet.



