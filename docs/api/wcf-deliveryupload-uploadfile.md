# DeliveryUpload — UploadFile

Upload a catalog file to the 2BA database through the 2BA Webservices. Each request uploads one compressed file of up to 2 GB.

This service is one of several ways to [upload files to 2BA](https://www.2ba.nl/documentatie/bestandsuitwisseling/upload-bestanden/){ target=_blank }. For files larger than 2 GB, use [SFTP](https://www.2ba.nl/documentatie/bestandsuitwisseling/upload-bestanden/via-sftp/){ target=_blank }.

## Before you start

You need:

1. A `ClientId` and `ClientSecret`, and a 2BA username and password. See [Access](wcf-introduction.md#access).
2. A valid access token. See [Security](wcf-introduction.md#security) and [OAuth2 / Identity](../oauth2/index.md).
3. A catalog file in one of the [accepted file formats](https://www.2ba.nl/documentatie/bestandsuitwisseling/bestandsformaten/){ target=_blank }, compressed with zip, 7z or gzip.

## Resource URL

```http
POST https://api.2ba.nl/1/streaming/DeliveryUpload/UploadFile
```

This is a streaming service. There is no JSON variant of this URL.

## Request

Send the file as `multipart/form-data`.

### Headers

| Header | Value |
|---|---|
| `Authorization` | `Bearer <access_token>` |
| `Content-Type` | `multipart/form-data` with a boundary. Most HTTP clients set this header when you send multipart content. |

### Form data

| Field | Required | Description |
|---|---|---|
| `file` | Yes | The catalog file, compressed with zip, 7z or gzip. The file name must end in `.zip`, `.7z` or `.gz`. The maximum file size is 2 GB. |

## Response

The service reports the result with an HTTP status code.

| Status | Description |
|---|---|
| `200` OK | The request was processed successfully. |
| `400` Bad Request | The `Content-Type` header was not supplied, the request did not contain a file, or the file extension was not `.zip`, `.gz` or `.7z`. |
| `401` Unauthorized | The access token is missing, invalid or expired. Refresh the access token and send the request again. |
| `500` Internal Server Error | An unspecified error occurred while processing the upload. |

See [Error codes](wcf-error-codes.md) for the error message format.

## Examples

=== "cURL"

    ```bash
    curl "https://api.2ba.nl/1/streaming/DeliveryUpload/UploadFile" \
      -H "Authorization: Bearer <access_token>" \
      -F "file=@catalog.zip"
    ```

=== "C#"

    The example requires .NET 6 or later. It streams the file from disk, so large files are not loaded into memory. When the access token has expired, it refreshes the token and retries once.

    ```csharp
    using System.Net;
    using System.Net.Http.Headers;

    // Implement with one of the OAuth2 flows, for example the
    // Resource Owner Password Credentials Grant and Refresh Access Token.
    public interface ITokenService
    {
        Task<string> GetAccessTokenAsync(CancellationToken cancellationToken);
        Task<string> RefreshAccessTokenAsync(CancellationToken cancellationToken);
    }

    public sealed class DeliveryUploadClient
    {
        private static readonly Uri UploadUri =
            new("https://api.2ba.nl/1/streaming/DeliveryUpload/UploadFile");

        // Reuse one HttpClient for the lifetime of the application.
        // Uploads can be up to 2 GB, so allow plenty of time.
        private static readonly HttpClient Client =
            new() { Timeout = TimeSpan.FromMinutes(30) };

        private readonly ITokenService _tokens;

        public DeliveryUploadClient(ITokenService tokens) => _tokens = tokens;

        public async Task UploadAsync(string filePath, CancellationToken cancellationToken = default)
        {
            var accessToken = await _tokens.GetAccessTokenAsync(cancellationToken);
            using var response = await PostFileAsync(filePath, accessToken, cancellationToken);

            if (response.StatusCode == HttpStatusCode.Unauthorized)
            {
                // The access token has expired. Refresh it and retry once.
                accessToken = await _tokens.RefreshAccessTokenAsync(cancellationToken);
                using var retryResponse = await PostFileAsync(filePath, accessToken, cancellationToken);
                await EnsureSuccessAsync(retryResponse, cancellationToken);
                return;
            }

            await EnsureSuccessAsync(response, cancellationToken);
        }

        private static async Task<HttpResponseMessage> PostFileAsync(
            string filePath, string accessToken, CancellationToken cancellationToken)
        {
            // Build a new request for every attempt. Request content can be sent only once.
            using var request = new HttpRequestMessage(HttpMethod.Post, UploadUri);
            request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);

            var fileContent = new StreamContent(File.OpenRead(filePath));
            fileContent.Headers.ContentType = new MediaTypeHeaderValue("application/octet-stream");

            request.Content = new MultipartFormDataContent
            {
                { fileContent, "file", Path.GetFileName(filePath) }
            };

            return await Client.SendAsync(request, cancellationToken);
        }

        private static async Task EnsureSuccessAsync(
            HttpResponseMessage response, CancellationToken cancellationToken)
        {
            if (response.IsSuccessStatusCode)
            {
                return;
            }

            var message = await response.Content.ReadAsStringAsync(cancellationToken);
            throw new HttpRequestException(
                $"Upload failed: {(int)response.StatusCode} {response.ReasonPhrase}. {message}",
                null,
                response.StatusCode);
        }
    }
    ```

## See also

- [Introduction — 2BA WCF API](wcf-introduction.md)
- [Refresh Access Token](../oauth2/oauth2-refresh-access-token.md)
- [DeliveryUpload in the API documentation (Swagger)](https://api.2ba.nl/1/docs/index.html?url=/1/docs/swagger.json#/DeliveryUpload/RESTServices.DeliveryUpload.UploadFile){ target=_blank }
- [Upload files to 2BA](https://www.2ba.nl/documentatie/bestandsuitwisseling/upload-bestanden/){ target=_blank }
