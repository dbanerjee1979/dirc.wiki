##Connect to an IRC server (like DALNet) with guest account and display the message of the day in a window

### User Interface

Use Functional Reactive Programming to implement the UI. Identified library which suits this purpose well:

http://hackage.haskell.org/package/reactive-banana-0.8.0.2

GTK support is not implemented. WX support is provided, but I'm having library conflicts between hkWX (which wants libwx version 2.9) and Ubuntu 14.04 (which as libwx version 3.0 in apt). I found an implementation someone posted on Github:

https://github.com/emonkak/reactive-banana-gtk/

But it is woefully out of date. I translated the code to modern reactive-banana, using reactive-banana-wx as a guide:

http://hackage.haskell.org/package/reactive-banana-wx-0.8.0.0/src/src/Reactive/Banana/WX.hs

At this point, I have enough to go on to implement the UI portion of this story.

### Networking

The Haskell Wiki has a good resource on networking and concurrency in the chat server tutorial:

https://www.haskell.org/haskellwiki/Implement_a_chat_server

The messages sent by the IRC server can be described by a pseudo-BNF described in the RFC. This can be used
to parse the message into tokens:

    data Token = Sender a | Message a | Param a

Thus the server response:

    :choopa.nj.us.dal.net NOTICE AUTH :*** Looking up your hostname...\r\n

Can be broken into the following tokens by a lexer:

    [ Sender "choopa.nj.us.dal.net", Message "NOTICE", Param "AUTH", Param "*** Looking up your hostname..." ]

This list of lexer tokens can be decomposed by the parser:

    parse (Sender s:Command "NOTICE":Param target:Param text:[]) -> Just $ Notice { sender = (Just s), target = target, text = text }
    ...
    parser _ = Nothing    
This makes the parsing process very clear and concise.

It might be beneficial to encode the Message type as a data structure:

    data Message = Notice { sender :: Maybe String, target :: String, text :: String }

### Rendering

Server messages will be rendered into a GTK TextBuffer in Courier font. IRC messages make use of ASCII
art, which will not render properly in a proportional font. A fixed-width font like Courier will ensure
that ASCII art looks correct.

NOTICE messages come in two varieties (seen so far) with differing targets. AUTH seems to be sent for
authentication messages sent before there is a user logged in. User messages, where the target is the
nickname, are informational messages sent to the user. The two types of messages will be distinguished
by a lock icon for AUTH and an info icon for user messages.

The Message Of The Day will be distinguished by rendering the text in blue in a yellow background.

For the purposes of this story, the application will be implemented as a window consisting of a single
TextView containing the TextBuffer.

### Message Of The Day

The Message of the Day is returned as a series of IRC replies:

| Response | Response Code |
|----------|---------------|
| 375      | RPL_MOTDSTART |
| 372      | RPL_MOTD      |
| 376      | RPL_ENDOFMOTD |
| 422      | ERR_NOMOTD    |

### Demo

The final result of implementing this story:

![Test](images/motd.png)