Add the namespace reference

``` C#
using CI.HttpClient;
```

## Make a GET request

``` C#
HttpClient client = new HttpClient();

// Send the GET request to the specified uri
client.Get(new System.Uri("http://httpbin.org/get"), HttpCompletionOption.AllResponseContent, (r) =>
{
    // This callback is raised when the request completes
    if (r.IsSuccessStatusCode)
    {
        // Read the response content as a string if the server returned a success status code
        string responseData = r.ReadAsString();
    }
});
```

## Send a FormUrlEncoded message

``` C#
HttpClient client = new HttpClient();

IDictionary keyValuePairs = new Dictionary()
{
    { "Key1", "Value1" },
    { "Key2", "Value2" },
};

IHttpContent content = new FormUrlEncodedContent(keyValuePairs);

client.Post(new Uri(url), content, HttpCompletionOption.AllResponseContent, r =>
{
    // Handle the response
});
```

##  Send a JSON message

``` C#
HttpClient client = new HttpClient();

IHttpContent content = new StringContent(jsonString, System.Text.Encoding.UTF8, "application/json");

client.Post(new Uri(url), content, HttpCompletionOption.AllResponseContent, r =>
{
    // Handle the response
});
```

## Upload a file with a filename

### Serialise your file to a byte array

``` C#
HttpClient client = new HttpClient();

MultipartFormDataContent multipartFormDataContent = new MultipartFormDataContent();

multipartFormDataContent.Add(new ByteArrayContent(fileBytes, "application/octet-stream"), "MyFile", "MyFile.txt");

client.Post(new Uri(url), multipartFormDataContent, HttpCompletionOption.AllResponseContent, r =>
{
    // Handle the response
}, (u) =>
{
    // Optional upload status callback
});
```

### Or open a stream on the file

``` C#
HttpClient client = new HttpClient();

MultipartFormDataContent multipartFormDataContent = new MultipartFormDataContent();

FileStream fileStream = new FileStream("MyFile.txt", FileMode.Open);

multipartFormDataContent.Add(new StreamContent(fileStream, "application/octet-stream"), "MyFile", "MyFile.txt");

client.Post(new Uri(url), multipartFormDataContent, HttpCompletionOption.AllResponseContent, (r) =>
{
    // Handle the response
}, (u) =>
{
    // Optional upload status callback
});
```

##  Add headers

``` C#
HttpClient client = new HttpClient();

client.Headers.Add("Accept", "application/json");
client.Headers.Add("MyCustomHeader", "SomeData");
```

These headers will be sent with all requests from this instance. You can also include headers at the request level when using [Send](https://github.com/ClaytonIndustries/HttpClient/wiki/Methods#send)

## Using with async / await

If you want to use the library in a more async way it's possible to do this using `TaskCompletionSource`. This will work as long as you are using AllResponseContent as the HttpCompletionOption.

``` C#
public Task<HttpResponseMessage> Get(string url)
{
    var task = new TaskCompletionSource<HttpResponseMessage>();

    HttpClient client = new HttpClient();

    client.Get(new Uri(url), HttpCompletionOption.AllResponseContent, r =>
    {
        task.SetResult(r);
    });

    return task.Task;
}
```