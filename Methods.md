## Abort

Aborts all requests on this instance

``` C#
httpClient.Abort();
```

## Delete

Sends a DELETE request to the specified Uri and returns the response. When returning the response body as a byte array, a completion option can be specified which details whether the download should be streamed and progress updates raised

### Response as a string
``` C#
httpClient.Delete(new Uri("http://httpbin.org/delete"), (r) => 
{
    // Raised when the download completes
});
```
### Response as a byte array
``` C#
httpClient.Delete(new Uri("http://httpbin.org/delete"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
});
```

## GetString

Sends a GET request to the specified Uri and returns the response body as a string

``` C#
httpClient.GetString(new Uri("http://httpbin.org/get"), (r) => 
{
    // Raised when the download completes
});
```

## GetByteArray

Sends a GET request to the specified Uri and returns the response body as a byte array. A completion option details whether the download should be streamed and progress updates raised 

``` C#
httpClient.GetByteArray(new Uri("http://httpbin.org/get"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
});
```

## Patch

Sends a PATCH request to the specified Uri and returns the response. When returning the response body as a byte array, a completion option can be specified which details whether the download should be streamed and progress updates raised. An UploadStatus callback can also be specified which reports the progress of the upload. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)

### Response as a string
``` C#
httpClient.Patch(new Uri("http://httpbin.org/patch"), new StringContent("Hello World"), (r) => 
{
    // Raised when the download completes
}, (u) =>
{
    // Raised periodically when uploading
});
```
### Response as a byte array
``` C#
httpClient.Patch(new Uri("http://httpbin.org/patch"), new StringContent("Hello World"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
}, (u) =>
{
    // Raised periodically when uploading
});
```

## Post

Sends a POST request to the specified Uri and returns the response. When returning the response body as a byte array, a completion option can be specified which details whether the download should be streamed and progress updates raised. An UploadStatus callback can also be specified which reports the progress of the upload. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)

### Response as a string
``` C#
httpClient.Post(new Uri("http://httpbin.org/post"), new StringContent("Hello World"), (r) => 
{
    // Raised when the download completes
}, (u) =>
{
    // Raised periodically when uploading
});
```
### Response as a byte array
``` C#
httpClient.Post(new Uri("http://httpbin.org/post"), new StringContent("Hello World"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
}, (u) =>
{
    // Raised periodically when uploading
});
```

## Put

Sends a PUT request to the specified Uri and returns the response. When returning the response body as a byte array, a completion option can be specified which details whether the download should be streamed and progress updates raised. An UploadStatus callback can also be specified which reports the progress of the upload. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)

### Response as a string
``` C#
httpClient.Put(new Uri("http://httpbin.org/put"), new StringContent("Hello World"), (r) => 
{
    // Raised when the download completes
}, (u) =>
{
    // Raised periodically when uploading
});
```
### Response as a byte array
``` C#
httpClient.Put(new Uri("http://httpbin.org/put"), new StringContent("Hello World"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
}, (u) =>
{
    // Raised periodically when uploading
});
```