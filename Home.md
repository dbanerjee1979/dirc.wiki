## What is this?

This is my attempt to create a basic IRC client written in Haskell. DIRC stands for Duke's IRC.

An IRC client is a great project to learn many parts of a language and platform. The areas covered will be a UI, networking and concurrency. The UI chosen for this project is GTK3 using the gtk3 wrappers for Haskell. The project is built and deployed using Cabal. The project will be structured using modules. This provides a fantastic grand tour of basic Haskell application development, from start to finish.

IRC is very useful for this purpose because the protocol is very simple. It is a text-based protcol with a simple command structure. Only one socket connection is required. The server sends commands, which are read from the socket. The client sends commands in the same form, which are written to the same socket.

[RFC 2812](https://tools.ietf.org/html/rfc2812) describes the protocol. However, IRC has evolved organically over the decades and so the RFC really only describes how most IRC servers *should* behave. But, the RFC is a good starting point.

## Basic Design Ideas

### Networking

I am planning on designing IRC server communication with the [Actor model](http://en.wikipedia.org/wiki/Actor_model). Each IRC server and each IRC channel will be modeled as actors, sending
and receiving high-level messages, to model the user experience of chatting on IRC.

I intend to roll my own Actor model even though there are Actor libraries available on hackage. This is an education experience, and I want to learn the nuts and bolts of the concurrency in Haskell. The building blocks I am looking at are [forkIO](http://hackage.haskell.org/package/base-4.7.0.1/docs/Control-Concurrent.html#v:forkIO) to "spark" off a computation into a separate thread and [channels](http://hackage.haskell.org/package/base-4.7.0.1/docs/Control-Concurrent-Chan.html) to manage communication between threads.

### UI

I am planning on using GTK, mostly because I am more familiar with it. I considered hsQML, the Haskell bindings over the Qt Quick toolkit, but I figure this project will be hard enough to do in Haskell, so sticking to familiar territory to ensure that I can finish the entire project without getting stuck in the weeds learning an new UI toolkit as well.

The UI will be developed as a Functional Reactive UI built using the Reactive Banana framework. The behavior
of the UI will be abstracted from the implementation through events and behaviors. Once I get this working in GTK, it might be fun to write implementations for other toolkits (like hsQML) or for even more fun, creating a web interface using Yesod and WebSockets. Some interesting directions for future work!