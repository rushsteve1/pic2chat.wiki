**Status: Draft**

The message format used by Pic2Chat is a relatively simple JSON-based
format. I say "JSON-based", but it uses such a small subset that the
distinction is largely meaningless and is mostly an implementation
detail.

All strings SHOULD be delimited with double quotation marks `"`.
Special characters in strings MUST be properly escaped.
Strings MUST be in [UTF-8 Encoding](https://tools.ietf.org/html/rfc3629).

Terminology in this document adheres to [RFC 2119](https://tools.ietf.org/html/rfc2119).

# Specification

The format is a JSON array with a series of values. Values MUST appear
in exactly the order specified in this document. The values are as
follows:

  - [Integer] UNIX timestamp in milliseconds that the message was sent as
    recorded by the sending client. Server-side validation MAY occur,
    but the server MUST NOT alter the timestamp in any way.

  - [String] Unique identifier of the user who sent the message. This
    identifier may be a username or ID of some kind, but SHOULD be
    globally unique to avoid confusing the user.

  - [String] MD5 hash of the concatenation of the following text and image
    values. This hash SHOULD be checked by the server and MAY be checked
    by the receiving client. If the final string value representing an
    image is omitted then this is the hash of just the string of the
    text sent by the user.

  - [String] value that is the text sent by the user. This is referred to as the "text" of the message.
    This SHOULD be given a size limit of some kind, but this is left up to the implementer.

  - [String] (optional)  value that is an image encoded as a [data
    URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs)
    adhering to the [RFC 3986](https://tools.ietf.org/html/rfc3986)
    and it's predecessors. This is referred to as the "image" of the message.
    It is RECOMMENDED that this image be in the
    [PNG format](https://tools.ietf.org/html/rfc2083) encoded in
    [base 64](https://developer.mozilla.org/en-US/docs/Glossary/Base64).
    This MAY be given a size limit of some kind, but this is left up to
    the implementer.

All values MUST be present EXCEPT the final value for the
image, which is optional and MAY be omitted. Thus the array MUST be
either 4 or 5 elements long, no more or less.
It is RECOMMENDED to omit the image value if there is none, and not to
send an empty string or a transparent image. Empty strings are not valid
image data URIs so may cause problems, and sending fully transparent images
is inefficient.

# Examples

A sample message array without an image URI.

``` json
[
  1601166503541,
  "steven",
  "ed076287532e86365e841e92bfc50d8c",
  "Hello World!",
]
```

A sample message array with an image URI and a GUID user identifier.

``` json
[
  1601166778467,
  "e551e1dc-a3d9-4d28-bf39-a828db6fd92d",
  "0295c4e204d972e88303308c60d83829",
  "Second sample message with an image",
  "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+P+/HgAFhAJ/wlseKgAAAABJRU5ErkJggg==",
]
```
