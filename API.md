We use [Google Protocol Buffers](https://developers.google.com/protocol-buffers/) to formalize our API.

You can find the specification in its own repository:
* [coolcrowd/spec](https://github.com/coolcrowd/spec)

In the `objectservice` directory are all files for the object-service API. You can find which route uses which protocol buffer specification [in our router](https://github.com/coolcrowd/object-service/blob/master/src/main/java/edu/kit/ipd/crowdcontrol/objectservice/rest/Router.java).

Our API can serve both, `application/protobuf` and `application/json`. `application/json` will be served by default, but you can specify the accepted response type using the [`accept` HTTP header](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html). The same works for inputs, just send the correct `content-type` header in your request.

Our JSON responses include values having the default value, which makes it easier for usage in e.g. JavaScript. All properties are specified as `snake_case` in the `.proto` files, but are mapped to `camelCase` in JSON, because that's the convention in JavaScript.