## Simple retry for errors with HTTP error codes 500-600

MSAL.NET implements a simple retry-once mechanism for errors with HTTP error codes 500-600

## Http 429 (Retry After)

When the Service Token Server (STS) is too busy because of “too many requests”, it returns an HTTP error [429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429). It may also return other HTTP error codes, such as 503. Along side the response it will add a [Retry-After header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After), which indicates that the client should wait before calling again. The wait delay is in seconds, as per spec. 

`MsalServiceException` surfaces `System.Net.Http.Headers.HttpResponseHeaders` as a property named `Headers`. You can therefore leverage additional information to the Error code to improve the reliability of your applications. In the case we just described, you can use the `RetryAfter` property (of type `RetryConditionHeaderValue`) and compute when to retry.
