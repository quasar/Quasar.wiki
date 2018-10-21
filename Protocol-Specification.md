# Protocol Specification

## Overview

The communication between the Quasar server and clients uses Transport Layer Security (TLS) with client & server certificates. TLS provides privacy and data integrity between the communicating components. TLS application data packets contain the Quasar payload, which consists of a 2 bytes unsigned message length and the compressed & serialized message.

```
---------------------------------------------------------------------
|                                                                   |
|  TLS Application Data                                             |
|      -----------------------------------------------------------  |
|      |       2 bytes         |             x bytes             |  |
|      | message length (= x)  | compressed & serialized Message |  |
|      -----------------------------------------------------------  |
--------------------------------------------------------------------
```

## TLS Authentication Description

Both sides of the connection are authenticated during the TLS handshake. The server allows only client certificates which are signed by the server itself and the client allows only server certificates which are used to sign the client certificate.

## Compression

The messages are compressed using QuickLZ. Both server-to-client messages and client-to-server messages are compressed.

## Serialization

The messages are serialized using Protocol Buffers by Google. Quasar uses the library *protobuf-net* which provides Protocol Buffers-compatible serialization/deserialization for .NET applications.