---
uid: ConnectionsHttpImplementing
description: "Implement periodic HTTP polling in a DataMiner connector with sessions, requests, responses, groups, and timers."
---

# Implementing HTTP communication

Periodically requesting information from a device via HTTP can be done as follows:

```mermaid
flowchart LR
    subgraph timerBox["Timer 1"]

        G1["Group 1"]
    end
    subgraph groupBox["Group 1"]

        S1["Session 1"]
    end
    subgraph sessionBox["Session 1"]
    end

    G1 --> groupBox
    S1 --> sessionBox

    classDef infoText fill:none,stroke:none,color:#FFFFFF
    classDef infoTextBlack fill:none,stroke:none,color:#000000
    class groupDesc,sessionDesc infoText
    class timerDesc infoTextBlack

    style timerBox fill:#EFF6FF,stroke:#DBEAFE,color:#000000
    style groupBox fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    style sessionBox fill:#1E3A8A,stroke:#172554,color:#FFFFFF
    style G1 fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    style S1 fill:#1E3A8A,stroke:#172554,color:#FFFFFF
```

```xml
<HTTP>
   <Session id="1" name="getData">
      <Connection id="1">
         <Request verb="GET" url="localhost/data.xml" />
         <Response statusCode="10">
           <Content pid="20"></Content>
         </Response>
      </Connection>
   </Session>
</HTTP>
<Groups>
   <Group id="1">
      <Name>getData</Name>
      <Description>Get Data</Description>
      <Content>
         <Session>1</Session>
      </Content>
   </Group>
</Groups>
<Timers>
   <Timer id="1">
      <Name>10s - Fast Timer</Name>
      <Time initial="true">10000</Time>
      <Interval>75</Interval>
      <Content>
         <Group>1</Group>
      </Content>
   </Timer>
</Timers>
```

The approach is very similar to serial communication: with HTTP, the content of the [Group](xref:Protocol.Groups.Group) will be a [session](xref:Protocol.HTTP.Session), whereas with serial communication a [Pair](xref:Protocol.Pairs.Pair) is used.

> [!NOTE]
> An example protocol "Skyline Example HTTP" is available in the [SkylineCommunications/SLC-C-Example_HTTP](https://github.com/SkylineCommunications/SLC-C-Example_HTTP) GitHub repository.

## Session

Here you can define the login method and login credentials if needed and possible proxy settings using the "loginmethod", "username" and "password" attributes.

In case credentials are specified, the DMA will first try authentication using the Basic Authentication scheme, since that one uses pre-authentication. If a 401 response (unauthorized) is returned, the response header will indicate which authentication schemes are allowed and DataMiner will try to authenticate again by using one of these.

A session contains one or more connections which in turn contain a request and response.

### Request

The following example shows an implementation of an HTTP request:

```xml
<Request verb="POST" url="/EquipmentInventoryRetrieval">
   <Headers>
      <Header key="Content-Type">text/xml;charset=UTF-8</Header>
      <Header key="SOAPAction">getAllEquipment</Header>
      <Header key="Accept-Encoding">gzip,deflate</Header>
   </Headers>
   <Data pid="101"></Data>
</Request>
```

Using the [verb](xref:Protocol.HTTP.Session.Connection.Request-verb) attribute, the request defines which HTTP method (or verb) is to be used, e.g., "GET", "POST", "PUT", etc.

The [url](xref:Protocol.HTTP.Session.Connection.Request-url) attribute defines the path, optionally including a query string and/or fragment string.

> [!NOTE]
>
> - Instead of using the [url](xref:Protocol.HTTP.Session.Connection.Request-url) attribute, you can specify the ID of a parameter that holds the request path. This is done using the [pid](xref:Protocol.HTTP.Session.Connection.Request-pid) attribute:
>
>   ```xml
>   <Request verb="GET" url="/barco-webservice/rest/NetworkWall/alarm">
>   <Request verb="GET" pid="5045"> <!-- content parameter 5045: "barco-webservice/rest/NetworkWall/alarm" -->
>   ```
>
>   - In case the *pid* attribute is used, parameter 5045 does not need a leading slash ("/").
>   - The parameter referred to in the *pid* attribute must be of type `string`.
>   - In case both the *url* and *pid* attributes are specified, the *pid* attribute will be ignored. Typically, only one of these attributes is specified.
>
> - It is also possible to specify an absolute URL (e.g., `http://google.com`), which possibly specifies another host (or IP address/port) than the one specified in the corresponding element connection.

However, this should be used only when there is no other option, because when the specified host becomes unavailable, the element will go into timeout, giving the impression that the host specified in the element wizard is no longer available.

#### Dynamic URL timing

When you use `Request@pid`, DataMiner reads the parameter value when the group executes the session, not when the group is added to the protocol queue. If you set different URLs and queue multiple groups using the same session before any of them executes, they use the last value set if it remains unchanged. See the [request pid attribute](xref:Protocol.HTTP.Session.Connection.Request-pid) for an example and a way to sequence distinct requests.

#### Request headers

Including a request header (e.g., "Accept" or "Content-Type") is possible by defining a header under `Request/Headers`. The request `Header@key` is an [HTTP request header](xref:Protocol.HTTP.Session.Connection.Request.Headers.Header-key), and its `pid` attribute can provide a dynamic value; without `pid`, the element content is used as a fixed value. See [Protocol.HTTP.Session.Connection.Request.Headers.Header](xref:Protocol.HTTP.Session.Connection.Request.Headers.Header).

DataMiner automatically adds `Accept-Encoding: gzip, deflate`, `User-Agent: DataMiner/1.0`, and `Connection: Keep-Alive` to HTTP requests. For `POST` and `PUT` requests, DataMiner sets `Content-Length`. Do not define these headers in the protocol unless you intentionally need a different value; do not define `Content-Length`.

#### Request data

By using either Data or Parameters, you can send data along with the HTTP request. See [Protocol.HTTP.Session.Connection.Request.Data](xref:Protocol.HTTP.Session.Connection.Request.Data) and [Protocol.HTTP.Session.Connection.Request.Parameters](xref:Protocol.HTTP.Session.Connection.Request.Parameters).

> [!IMPORTANT]
> DataMiner does not perform any encoding on the provided data. Therefore, if you are, for example, building a URL for a GET request with a query string or the body of a POST request with content type "application/x-www-form-urlencoded", you must ensure that the data is using [percent-encoding](https://datatracker.ietf.org/doc/html/rfc3986#section-2.1) (also known as URL encoding) to avoid misinterpretation of the provided data. Otherwise, the provided data might be misinterpreted by the server in case the data contains characters from the [reserved character set](https://datatracker.ietf.org/doc/html/rfc3986#section-2.2) (e.g., '&amp;').

> [!NOTE]
> Either *Parameters* or *Data* should be used, not both. If both are used together, only the content of *Parameters* will be included in the request.

The content specified in Data will either be appended unaltered to the URL (in case of GET request) or put in the body (POST request).

For example, consider the following request:

```xml
<Request verb="GET" url="Example.html">
  <Data>This is example data.</Data>
</Request>
```

When GET is specified as the request verb, the resulting request is as follows:

```
GET http://127.0.0.1:8888/Example.htmlThis%20is%20example%20data. HTTP/1.1
Connection: Keep-Alive
User-Agent: DataMiner/1.0
Host: 127.0.0.1:8888
```

When POST is specified as the request verb, the resulting request is as follows:

```
POST http://127.0.0.1:8888/Example.html HTTP/1.1
Connection: Keep-Alive
User-Agent: DataMiner/1.0
Content-Length: 21
Host: 127.0.0.1:8888


This is example data.
```

The content specified in Parameters will either be appended to the URL (in case of GET request) or put in the body (POST request).

For example, consider the following request:

```xml
<Request verb="GET" url="Example.html">
   <Parameters>
      <Parameter key="a">Example value!</Parameter>
      <Parameter key="b">20</Parameter>
   </Parameters>
</Request>
```

The resulting request is:

```
GET http://127.0.0.1:8888/Example.html?b=20&a=Example%20value HTTP/1.1
Connection: Keep-Alive
User-Agent: DataMiner/1.0
Host: 127.0.0.1:80
```

In case the same request is sent, but now specifying POST as verb, the result is the following request:

```
POST http://127.0.0.1:8888/Example.html HTTP/1.1
Connection: Keep-Alive
User-Agent: DataMiner/1.0
Content-Length: 20
Host: 127.0.0.1:8888
 

b=20&a=Example value
```

### Response

In the response, it is possible to capture the status line, headers and body of the response message.

The following example gives an overview of how to capture the different parts of the response:

```xml
<Response statusCode="1001">
  <Headers>
    <Header key="Content-Type" pid="1002"></Header>
  </Headers>
  <Content pid="1000"></Content>
</Response>
```

Using the [statusCode](xref:Protocol.HTTP.Session.Connection.Response-statusCode) attribute, you can specify the ID of the parameter in which the status line (e.g., "HTTP/1.1 200 OK") should be put.

#### Status codes and retries

DataMiner behaves as follows based on the received status code:<!-- RN 5132 -->

- 2xx (Success): No additional action is performed.
- 3xx (Redirection): In case the location response header is present, automatically redirect (301 ""Moved permanently"", 303 "See other", 307 "Temporary redirect", etc.). Note that in case this automatic redirection is not desired, this can be disabled by specifying the [customRedirect](xref:Protocol.Type-communicationOptions#customredirect) communication option. If `customRedirect` is specified, the protocol implements the redirection logic. In case nothing is done, the element will go into timeout. In case no location response header is returned (300: Multiple choices, 306: Unused), the element will go into timeout.
- 4xx (Client error): The element will go into timeout.
- 5xx (Server error): The element will go into timeout.

A retry mechanism (as configured in the element connection settings) is triggered when an HTTP request times out (i.e., upon reception of the WINHTTP_ERROR_TIMEOUT error) and when the SLPort process is unable to connect to the web server (i.e., upon reception of the ERROR_WINHTTP_CANNOT_CONNECT, ERROR_WINHTTP_SECURE_FAILURE, or SEC_E_BUFFER_TOO_SMALL error).<!-- RN 13111, RN 34888 --> Any other error does not trigger the retry mechanism and will typically cause the request to time out.

> [!NOTE]
> HTTP communication logging can be enabled by setting information logging to level 3.<!-- RN 14439 -->

> [!TIP]
> See also: [Change-based event handling](xref:InnerWorkingsChangeBasedEventHandling)

#### Response headers and content

Capture a response header only under `Response/Headers`. The response `Header@key` is an [HTTP response header](xref:Protocol.HTTP.Session.Connection.Response.Headers.Header-key), and its required `pid` attribute identifies the parameter that receives the value. Request headers and response headers have separate schema ownership and must not be interchanged. See [Protocol.HTTP.Session.Connection.Response.Headers.Header](xref:Protocol.HTTP.Session.Connection.Response.Headers.Header).

The HTTP status line is a response marker, not a response header. Capture it with the [Response@statusCode](xref:Protocol.HTTP.Session.Connection.Response-statusCode) attribute. Capture the message body by specifying the parameter ID in [Content@pid](xref:Protocol.HTTP.Session.Connection.Response.Content-pid).

## See also

- [Configuring port settings](xref:Connections#configuring-port-settings) for recommended HTTP(S) port settings
