## What is this?

This is my attempt to create a basic IRC client written in Haskell. DIRC stands for Duke's IRC.

An IRC client is a great project to learn many parts of a language and platform. The areas covered will be a UI, networking and concurrency. The UI chosen for this project is GTK3 using the gtk3 wrappers for Haskell. The project is built and deployed using Cabal. The project will be structured using modules. This provides a fantastic grand tour of basic Haskell application development, from start to finish.

IRC is very useful for this purpose because the protocol is very simple. It is a text-based protcol with a simple command structure. Only one socket connection is required. The server sends commands, which are read from the socket. The client sends commands in the same form, which are written to the same socket.

[RFC 2812](https://tools.ietf.org/html/rfc2812) describes the protocol. However, IRC has evolved organically over the decades and so the RFC really only describes how most IRC servers *should* behave. But, the RFC is a good starting point.

## Basic Design Ideas

### The Server

### The UI