The library support automatic retries when encountering HTTP 429 Too Many Requests from the server. To enable this feature, set the `AutoRetry` flag in the options object (default is false). You can also set the number of retries to perform by setting the `NumberOfRetries` flag (default is 5).

    var options = new Options
        {
            AutoRetry = true,
            NumberOfRetries = 10,

            ClientId = "...",
            ClientSecret = "...",
            RedirectUri = "..."
        };