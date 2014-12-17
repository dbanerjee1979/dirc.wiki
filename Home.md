## What is this?

This is my attempt to create a basic IRC client written in Haskell. 

An IRC client is a great project to learn many parts of a language and platform. The areas covered will be a UI, the networking stack and multithreading.

IRC is very useful for this purpose because the protocol is very simple. It is a text based protcol with a simple command structure. Only one socket connection is required. The server sends commands, which are read from the socket. The client sends commands in the same form, which are written to the same socket.

[RFC 2812](https://tools.ietf.org/html/rfc2812) describes the protocol. However, IRC has evolved over decades and the RFC describes how most IRC servers behave. But, the RFC is a good starting point.



