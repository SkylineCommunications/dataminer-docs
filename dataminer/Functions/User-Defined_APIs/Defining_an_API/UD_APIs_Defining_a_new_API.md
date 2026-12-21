---
uid: UD_APIs_Define_New_API
description: "Define user-defined APIs, create automation scripts, handle trigger inputs and outputs, and configure routes, tokens, and request headers."
---

# Defining a new API

To create a new API, follow these steps as detailed below:

1. [Create the API automation script](#creating-the-api-automation-script)
1. [Create the API definition(s) and any required token(s)](#creating-an-api-and-tokens-in-dataminer-automation)
1. [Configure the UserDefinableApiEndpoint extension module](#configuring-the-userdefinableapiendpoint-extension-module)

> [!NOTE]
> This is the recommended workflow when creating new APIs using new scripts. If you want to use an existing script for the API, see [Using existing scripts](xref:UD_APIs_Using_existing_scripts).

## Creating the API automation script

To define an API, you will need an automation script that contains the logic of the API. This automation script needs the `OnApiTrigger` entry point method, which will be executed when the API is triggered. The entry point should look like this:

```csharp
using Skyline.DataMiner.Automation;
using Skyline.DataMiner.Net.Apps.UserDefinableApis;
using Skyline.DataMiner.Net.Apps.UserDefinableApis.Actions;

public class Script
{
    [AutomationEntryPoint(AutomationEntryPointType.Types.OnApiTrigger)]
    public ApiTriggerOutput OnApiTrigger(IEngine engine, ApiTriggerInput requestData)
    {
        var method = requestData.RequestMethod;
        var route = requestData.Route;
        var body = requestData.RawBody;

        return new ApiTriggerOutput
        {
            ResponseBody = $"Received {method} request for route: '{route}' with body: '{body}'",
            ResponseCode = (int) StatusCode.Ok,
        };
    }
}
```

> [!NOTE]
>
> - When developing the API script in DIS, make sure to update the *Skyline.DataMiner.Dev.Automation* NuGet package to its latest version so the types of the User-Defined APIs feature are available.
> - The `Run` method is not required in the script, but the entry point method must reside in the `Script` class, just like in any other DataMiner scripts.

### Input

The entry point method has two parameters.

- The `IEngine` object can be used to interact with the DataMiner Automation engine.

- The `ApiTriggerInput` is an object that contains information about the API trigger. It has the following properties:

  | Property | Type | Description |
  |--|--|--|
  | RequestMethod | `RequestMethod` | The HTTP method of the request. See [RequestMethod](#requestmethod). |
  | Route | `string` | The suffix of the URL that this API call is triggered with. Having this available makes it possible to reuse the same script for different routes. See [Route](#route).|
  | RawBody | `string` | The full body of the HTTP request as a string. This can be deserialized and used in the script. See [User input data](#user-input-data). |
  | Parameters | `Dictionary<string, string>` | Contains the deserialized parameters if you select *Dictionary (parsed from JSON)* when configuring the API. See [User input data](#user-input-data). |
  | Context | [ApiTriggerContext](#apitriggercontext) | Contains properties with info about the request. Available from DataMiner 10.3.9/10.4.0 onwards. <!-- RN 37015 --> |
  | QueryParameters | [IQueryParameters](#query-parameters) | Contains the request query string parameters. Available from DataMiner 10.4.1/10.5.0 onwards. <!-- RN 37733 --> |
  | RouteParameters | `Dictionary<string, string>` | Contains the path parameter values captured from a dynamic route. Available from DataMiner 10.6.8/10.7.0 onwards. <!-- RN 45681 --> See [Route parameters](#route-parameters). |
  | RequestHeaders | `IHeaders` | Contains the HTTP request headers forwarded to the script. See [Request headers](#request-headers). |

#### ApiTriggerContext

  | Property | Type | Description |
  |--|--|--|
  | TokenId | `Guid` | Contains the ID of the [ApiToken](xref:UD_APIs_Objects_ApiToken) with which the API is triggered. Available from DataMiner 10.3.9/10.4.0 onwards<!-- RN 36856 --><!-- RN 37015 -->. |

> [!NOTE]
> From DataMiner 10.7.0/10.7.2 onwards<!-- RN 47268 -->, `TokenId` is empty (`Guid.Empty`) when the API is triggered in a user context, because no API token is used.

#### RequestMethod

You can use the *RequestMethod* property to check the HTTP method of the trigger. It can contain the following values:

- *Get*
- *Put*
- *Post*
- *Delete*

This makes it possible to define the four CRUD (create, read, update, delete) actions in one script. If one or more methods should not be used, you can return a status code 405 (see [ResponseCode](#responsecode)).

#### User input data

You can pass input data to the API in query parameters, request body or request headers.

- You can use [query parameters](#query-parameters), which allow you to pass data in a key-value format.
- You can use the [request body](#request-body), which you can either deserialize yourself in your script, or you can have deserialized to a key-value format by the built-in deserialization.
- You can use [request headers](#request-headers), which allows you to pass data via the HTTP request header format in your request.

##### Query parameters

Query parameters are available in the *QueryParameters* property in the `ApiTriggerInput`. `IQueryParameters` exposes the following methods:

| Method name | Return type | Summary |
|-------------|-------------|---------|
| `TryGetValues(string key, out List<string> values)` | `bool` | Tries to get the values for the associated key. Returns `true` in case one or more values are found for the key, and `false` if not. The values will be in the `out` parameter. |
| `TryGetValue(string key, out string value)` | `bool` | Tries to get the value for the associated key. Returns `true` in case a value is found for the key, and `false` if not. The value will be in the `out` parameter. In case there are multiple values, the first value will be returned. |
| `GetAllKeys()` | `List<string>` | Returns all keys for which there is a value. |
| `ContainsKey(string key)` | `bool` | Returns whether the key is present or not. |

> [!NOTE]
>
> - Multiple values can be added for one key.
> - Query parameter keys are case-sensitive.
> - The maximum size for the query string is 2 KB.
> - Query parameters are available from DataMiner 10.4.1/10.5.0 onwards.<!-- RN 37733 -->

##### Request body

There are two ways to pass the request body to the API script if you make use of the *OnApiTrigger* entry point method. Which way is used depends on the selected option in the dropdown when you define the API in Cube. See [Creating the API definition(s)](#creating-an-api-and-tokens-in-dataminer-automation).

- If *Dictionary (parsed from JSON)* is selected, the JSON body of the HTTP request will automatically be converted to a `Dictionary<string, string>` in the `Parameters` property of the `ApiTriggerInput` object. In the `RawBody` property, the raw string body will remain available.

  > [!NOTE]
  > Note that only JSON in the form of key-value pairs is accepted as parameters. For example:
  >
  > ```json
  > {
  >     "userName" : "JohnDoe",
  >     "limit" : "10"
  > }
  > ```

- If the default option *Raw body* is selected, the `Parameters` property will contain an empty `Dictionary<string, string>`. In this case, you will need to take care of the deserialization of the raw body string which can be found in the `RawBody` property.

> [!TIP]
> To see how these two options are used in an API script, see [API script examples](xref:UD_APIs_API_script_examples).

##### Request headers

From DataMiner 10.7.0/10.7.2 onwards, the `RequestHeaders` property contains the HTTP request headers. Header names are matched without regard to casing. The `IHeaders` interface exposes the following methods:

| Method | Return type | Description |
|--|--|--|
| `TryGetValue(string name, out string value)` | `bool` | Returns the first value for the named header. Returns `false` if the header has no values. |
| `TryGetValues(string name, out IReadOnlyList<string> values)` | `bool` | Returns a read-only snapshot of all values for the named header, in order. Returns `false` if the header has no values. Only applicable if triggers arrive through the SLNet message, multiple values are joined via a comma separated string in the endpoint DxM. |
| `AsDictionary()` | `Dictionary<string, List<string>>` | Returns a copy of all headers and values. |

The endpoint does not forward the [reserved request headers](xref:UD_APIs_Triggering_an_API#request-headers) to the script.

#### Route

The route describes the URL route where the API will be available. It is a suffix that comes after the base URL `{hostname}/api/custom/`.

- The route must **not start or end with a forward slash** (`/`).
- The route must be **unique** for each API definition. When it is saved, DataMiner will automatically check this to prevent conflicts.
- Routes are **case-insensitive**.

For example, if you want to create an API to retrieve the status of all encoders in your system, a logical route would be `encoders/status`. The full API call would then look like this:

```txt
HTTP GET mydataminer.customer.local/api/custom/encoders/status
```

> [!TIP]
> We recommend that you keep routes simple and straightforward. For some great tips on this, refer to [restfulapi.net](https://restfulapi.net/resource-naming/).

##### Route parameters

From DataMiner 10.6.8/10.7.0 onwards<!-- RN 45681 -->, a route can include **dynamic segments** written as `{parameterName}`. When a request matches a dynamic route, the value at each dynamic position in the URL path is captured and made available in `ApiTriggerInput.RouteParameters`. The key is the segment name from the route template, and the value is the exact path segment from the request URL.

For example, a route of `items/{id}` matches a request to `items/42`. In that case, the `id` parameter is captured with the value `42`, which the script can retrieve via `RouteParameters["id"]`. A route with multiple dynamic segments, such as `repositories/{owner}/{repo}/issues/{issueId}`, captures each segment separately.

A dynamic segment only captures the value of a single path segment, so a captured value can never contain a `/` character. For example, with a route of `tickets/{ticketId}`, a request to `tickets/eu/123` does not match, because the `/` splits the path into separate segments. As a result, `ticketId` is not filled with `eu/123`.

A dynamic segment must occupy the entire path segment. It cannot be prepended or appended with other characters. It should start with an opening curly brace (`{`) and end with a closing curly brace (`}`).

- Valid: `tickets/{ticketId}/status`
- Invalid: `actions/do{name}action`
- Invalid: `orders/{id}-details`

When a request could match both a static and a dynamic route:

- A static route always takes priority over a dynamic route.
- Among dynamic routes, templates with more literal segments take priority. For example, `foo/{bar}` takes precedence over `{foo}/bar` for a request to `foo/bar`.

> [!NOTE]
>
> - For static route matches, `RouteParameters` is an empty dictionary.
> - Parameter names must be written as a well-formed `{name}` placeholder and cannot contain `/`, `{`, `}`, `?`, `*`, `:`, or `=`. Each parameter name must be unique within the route.
> - Two routes that could match the same request path are considered conflicting and cannot coexist. For example, `ticket/{id}` and `ticket/{ticketId}` conflict. See [RouteInUse](xref:UD_APIs_Objects_ApiDefinition#errors).

> [!TIP]
> For an example, see [Using route parameters](xref:UD_APIs_API_script_examples#using-route-parameters).

##### Route limitations

- **URL length:** URLs with routes exceeding 260 characters in total will result in an HTTP 500 error. This limit includes the mandatory `api/custom/` prefix. If you need to pass large amounts of data, consider using request body parameters or query string parameters instead of extended path segments.

- **Empty path segments:** Dynamic routes cannot have empty path segments. When a request contains a double slash (e.g., `api/custom/test//this`), it is normalized to a single slash (`api/custom/test/this`). This means a dynamic route cannot match or capture empty segments between slashes, which is consistent with standard URL handling behavior.

- **Invalid characters in path segments:** The following characters cannot be used in path segments: `/`, `:`, `<`, `>`, `*`, `?`. These are reserved characters in URLs or operating systems and will cause the route to be invalid.

### Output

The entry point method returns an instance of the `ApiTriggerOutput` class. This will be used to determine the response to the API caller.

The `ApiTriggerOutput` object has the following properties:

| Property | Type | Description |
|--|--|--|
| ResponseCode | int | The HTTP status code. See [ResponseCode](#responsecode). |
| ResponseBody | string | Contains the response body as a string. The size of this response body is limited to 29 MB. |
| ResponseBodyBytes | byte[] | Contains the response body as a byte[]. The size is limited to 29 MB. Takes precedence over *ResponseBody* when set. Available from DataMiner 10.6.1/10.7.0 onwards.<!-- RN 44158 -->|
| ResponseHeaders | IHeaders | HTTP headers that will be added to the response. See [ResponseHeaders](#responseheaders). |

> [!NOTE]
>
> - A valid output instance always has to be returned.
> - A default Content-Type header is returned in every response, but this is overridable (see [ResponseHeaders](#responseheaders)):
>   - "application/json" for *ResponseBody*
>   - "application/octet-stream" for *ResponseBodyBytes*

#### ResponseCode

The status of the API trigger request is reflected in the `ResponseCode` property of the `ApiTriggerOutput`. This is an integer, so any valid HTTP status code can be passed here.

You can also use the `StatusCode` enum, which contains suggestions, and cast that to an integer. These are the values of the enum:

| Name | Value | Description |
|--|--|--|
| Ok | 200 | The request got executed successfully. |
| Created | 201 | The request succeeded, and a new resource was created as a result. |
| Accepted | 202 | The request was received, but not executed yet. Could be used for long-running async actions. |
| NoContent | 204 | There is no content to return for the request, but the request did succeed. |
| BadRequest | 400 | There was a client error, e.g., wrong parameters. |
| NotFound | 404 | The requested document was not found. |
| MethodNotAllowed | 405 | The HTTP method is not valid for this request. For example `DELETE` is used while `GET` was expected. |
| InternalServerError | 500 | Return this if something went wrong in your automation script, e.g., you try to write to a file, but the file is in use by another application. |

> [!TIP]
> For more insight into which HTTP status codes to use in which circumstances, see [HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).

#### ResponseHeaders

You can add HTTP headers to the response by adding them to the *ResponseHeaders* property in the `ApiTriggerOutput`. `IHeaders` exposes the following methods:

| Method | Description | Example |
|--|--|--|
|`void Add(string name, string value)`|Adds a header with a single value, where "name" is the header name, or adds the value to the existing header.|`Add("Location", "/api/item/101)`|
|`void Add(string name, IEnumerable<string> values)`|Adds a header with multiple values, where "name" is the header name, or adds values to the existing header.|`Add("Accept", new List<string>(){"text/plain", "text/html"})`.|
|`void Add(string name, params string[] values)`|Adds a header with multiple values, where "name" is the header name, or adds values to the existing header.|`Add("Accept", "text/plain", "text/html")`|
|`void Set(string name, string value)`|Sets (overwrites) a header with a single value, where "name" is the header name.|`Set("Location", "/api/item/101)`|
|`void Set(string name, List<string> values)`|Sets (overwrites) a header with multiple values, where "name" is the header name.|`Set("Accept", new IEnumerable<string>(){"text/plain", "text/html"})`.|
|`void Set(string name, params string[] values)`|Sets (overwrites) a header with multiple values, where "name" is the header name.|`Set("Accept", "text/plain", "text/html")`|
|`Dictionary<string, List<string>> AsDictionary()`|Returns all headers as a dictionary.|`output.ResponseHeaders.AsDictionary()`|

The headers listed below are **blocked** and will result in an error if you try to set them. This list can be updated in the future.

- Access-Control-Allow-Origin
- Access-Control-Allow-Credentials
- Access-Control-Expose-Headers
- Access-Control-Allow-Methods
- Access-Control-Max-Age
- Vary
- Content-Length (automatically set)
- Set-Cookie
- WWW-Authenticate
- Proxy-Authenticate
- Transfer-Encoding
- Connection
- Upgrade
- Trailer
- TE
- Via
- Server
- Date (automatically set)
- Strict-Transport-Security

> [!NOTE]
>
> - The *ResponseHeaders* property can be used from DataMiner 10.5.12/10.6.0 onwards.<!-- RN 43705 -->
> - By default, each response includes a *Content-Type* header set to "application/json" for string responses or set to "application/octet-stream" for bytes responses. This can be overridden if needed.<!-- RN 43960 -->
> - Keep the size of headers and values limited. Hard limits depend on the version of your web server.
> - Null values are not allowed. Use *string.Empty* when adding a header with an empty value.

## Creating an API and tokens in DataMiner Automation

> [!NOTE]
>
> - Before you try to execute this procedure, make sure you have the user permissions available under [Modules > User-Defined APIs](xref:DataMiner_user_permissions#modules--user-defined-apis).
> - You can also create an API and tokens directly in code, for example if an API setup needs to be deployed in the install script of an application package. See [Creating APIs and tokens in code](xref:UD_APIs_Creating_in_code).

1. Open your API script in the Automation module in DataMiner Cube and click *Configure API* at the bottom of the window.

   This will open a window where you can create the API.

   ![Creating an API](~/dataminer/images/UDAPIS_CreateAPI.png)<br>
   *Creating an API in DataMiner 10.3.6*

   > [!NOTE]
   > You will only be able to see the button *Configure API*  in the UI if the following conditions are met:
   >
   > - You are using DataMiner 10.3.6 or higher.
   > - The DataMiner System has an active Indexing Engine (e.g., Elasticsearch).
   > - You have the permission to read API definitions.

1. Add a description (optional).

1. In the *URL* box, specify the unique [route](#route).

1. If you want to parse the JSON body of the HTTP request to a dictionary, make sure *Dictionary (parsed from JSON)* is selected. See [User input data](#user-input-data).

   > [!NOTE]
   > Leave *Method to be executed* set to the default selection. This option should only be changed for legacy scripts without the `OnApiTrigger` entry point. See [Using existing scripts](xref:UD_APIs_Using_existing_scripts).

1. Under *Tokens*, select the tokens that need access. You can also create new tokens using the *New token* button.

   From DataMiner 10.6.9/10.7.0 onwards<!--RN 45751-->, when creating or editing a token, you can configure a rate limit:

   - *Limit* (1): Maximum number of requests allowed within the configured window (from 1 to 100).

   - Window (2): Sliding time window during which the limit applies (from 1 second to 1 day).

   - Notice generation (3): Available from DataMiner 10.5.0 [CU20]/10.6.0 [CU8]/10.6.11 onwards<!--RN 46336-->. Enables a notice when the token reaches its configured rate limit. This option is disabled by default.

     > [!NOTE]
     > In earlier versions, this setting is not available in the UI. Where supported, configure `GenerateNotice` through the C# API instead. See [RateLimit](xref:UD_APIs_Objects_ApiToken#ratelimit).

   ![*Create API token* pop-up window](~/dataminer/images/Create_API_Token.png)<br>*Create API token window in DataMiner 10.6.11*

   New tokens are created with a default rate limit of 60 requests per minute.

   > [!NOTE]
   >
   > - At least one token has to be linked before the API can be triggered using token-based authentication. For user-context triggering, see [User-context triggering](xref:UD_APIs_Triggering_an_API#user-context-triggering).
   > - A configured rate limit restricts the number of requests a client can make within a specified time window. However, it does not guarantee that the server can process all requests up to that limit. Actual throughput depends on several factors, including the execution time of the API script, the number of concurrently active tokens, and overall server load.

   > [!CAUTION]
   > Once a token is created with a specified secret, **it is not possible to retrieve that secret again**. The value is stored securely in the database with a non-reversible hashing function. Make sure to save it somewhere secure or pass it in a secure way to the API user.

> [!NOTE]
> You can change your API configuration at any time on the [User-Defined APIs page in System Center](xref:UD_APIs_Viewing_in_Cube#configuring-apis-and-tokens). Alternatively, you can also open this window in the Automation module again to change the settings.

## Configuring the UserDefinableApiEndpoint extension module

Make sure the *UserDefinableApiEndpoint* DxM has been configured to match your API needs. For more information, refer to [UserDefinableApiEndpoint configuration](xref:UD_APIs_UserDefinableApiEndpoint#configuring-the-dxm).

If you have already configured the DxM, there is no need to repeat this step for each user-defined API you create.
