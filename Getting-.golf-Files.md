# DEPRICATED: This package is no longer supported

### See the [renderer-react-demo](https://github.com/AI-NC/renderer-react-demo) for the new method of using the AI-NC renderer.

# Using the AI-NC API

The AI-NC API provides a way to generate '.golf' files from '.step' files that can be loaded into the AI-NC Web Renderer. This API is currently in beta and has one endpoint that accepts a '.step' file in bytes as the request body, and the user's authentication in the header. The API will then parse the '.step' file and return a '.golf' file that can be loaded into the renderer.

## Saving '.golf' files

During beta the the '.golf' file format is likely to change, as such saving the files is **not recommended**. A new request should be sent each time a user wishes to view a file. Once the renderer is out of beta this recommendation may change.

## Endpoint

The endpoint for the AI-NC API is currently:

```
POST https://api.ai-nc.com/step
```

## Request

The request to the AI-NC API should be a POST request with the following components:

### Headers

| Header Name | Required | Type | Description |
|-------------|----------|------|-------------|
| `ainc-api-token` | Yes | String | User's authentication token |

### Request Body

The request body should contain the binary data of the '.step' file.

## Response

The AI-NC API will respond with the bytes of the successfully parsed model, or an error message.

_Details of error reporting TBC_

## Authentication

To use the AI-NC API, you will need to authenticate your requests by providing an API token in the `ainc-api-token` header. Please contact AI-NC support to obtain an API token.

This token is used to link your usage to your account, for cloud credits and billing. As such you should not be using this key in your front end application, but should instead be routing requests via a server.

## Additional Information

If you require further information or have any questions about the AI-NC API, please contact AI-NC support.

# Example TypeScript API request

This is an example of using Typescript and the axios library generate a .golf file.

```typescript
/**
 * An example function of getting a .golf file from the AI-NC API
 * 
 * **DO NOT DO THIS IN A FRONT END APPLICATION**, it will expose your API key to anyone using your website
 * 
 * @param buffer A buffer containing the bytes of the .step file to load
 * @returns A Uint8Array containing the raw bytes of a .golf file
 */
async get_golf(buffer: ArrayBuffer): Promise<Uint8Array> {

  let response = await axios.post(API_ADDRESS, buffer, { responseType: 'arraybuffer', headers: { "ainc-api-token": API_KEY } });

  return new Uint8Array(response.data);
}
```

The key points to note are that some JS/TS request handlers will need you to specify that your response body is bytes. Otherwise they will convert it into a string and corrupt the file. This is what the `{ responseType: 'arraybuffer' }` is telling axios.

Also as per the comment this API request should not be done on a public front end, as it will expose your API key.