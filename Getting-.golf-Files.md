# Using the AI-NC API

The AI-NC API provides a way to generate '.golf' files from '.step' files that can be loaded into the AI-NC Web Renderer. This API is currently in beta and has one endpoint that accepts a '.step' file in bytes as the request body, and the user's authentication in the header. The API will then parse the '.step' file and return a '.golf' file that can be loaded into the renderer.

## Saving '.golf' files

During beta the the '.golf' file format is likely to change, as such saving the files is **not recommended**. A new request should be sent each time a user wishes to view a file. Once the renderer is out of beta this recommendation may change.

## Endpoint

The endpoint for the AI-NC API is currently:

```
POST TODO
```

## Request

The request to the AI-NC API should be a POST request with the following components:

### Headers

| Header Name | Required | Type | Description |
|-------------|----------|------|-------------|
| `Authorization` | Yes | String | User's authentication token |

### Request Body

The request body should contain the binary data of the '.step' file.

## Response

The AI-NC API will respond with the bytes of the successfully parsed model, or an error message.

_Details of error reporting TBC_

## Authentication

To use the AI-NC API, you will need to authenticate your requests by providing an API token in the `Authorization` header. Please contact AI-NC support to obtain an API token.

## Additional Information

If you require further information or have any questions about the AI-NC API, please contact AI-NC support.
