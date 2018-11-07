> The HttpCompletionOption specifies whether the response should be streamed or read in full. If StreamResponseContent is specified the response callback will be raised each time a chunk of data has been read from the server. If AllResponseContent is specified then the response callback will only be raised once when the download is complete

> The upload callback does not need to be specified if you don't require upload progress reporting

## Abort

Aborts all requests on this instance

``` C#
httpClient.Abort();
```

## Delete

Sends a DELETE request to the specified Uri and returns the response. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)


### Without content
``` C#
httpClient.Delete(new Uri("http://httpbin.org/delete"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
});
```

### With content
``` C#
httpClient.Delete(new Uri("http://httpbin.org/delete"), new StringContent("Hello World"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
}, (u) =>
{
    // Raised periodically when uploading
});
```

## Get

Sends a GET request to the specified Uri and returns the response

``` C#
httpClient.Get(new Uri("http://httpbin.org/get"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
});
```

## Patch

Sends a PATCH request to the specified Uri and returns the response. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)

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

Sends a POST request to the specified Uri and returns the response. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)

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

Sends a PUT request to the specified Uri and returns the response. Data to be sent is specified as an IHttpContent, the available types are detailed [here](https://github.com/ClaytonIndustries/HttpClient/wiki/Content-Types)

``` C#
httpClient.Put(new Uri("http://httpbin.org/put"), new StringContent("Hello World"), HttpCompletionOption.AllResponseContent, (r) => 
{
    // Raised either when the download completes or periodically depending on the HttpCompletionOption
}, (u) =>
{
    // Raised periodically when uploading
});
```