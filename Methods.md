## Abort

Aborts all requests on this instance

``` C#
httpClient.Abort();
```

## Delete

Sends a DELETE request to the specified Uri and returns the response. When returning the response body as a byte array, a completion option can be specified which details whether the download should be streamed and progress updates raised

``` C#
httpClient.Delete(new Uri("http://httpbin.org/delete"), (r) => 
{
    // Raised when the download completes
});
```

``` C#
httpClient.Delete(new Uri("http://httpbin.org/delete"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
});
```