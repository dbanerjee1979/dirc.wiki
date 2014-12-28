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
and:

    data Token = Message MessageType

The parser/lexer should be robust enough to handle multiple separating spaces and different combinations of CR and LF characters.

### Character Encoding

Haskell's String type is actually a synonym for [Char], and Char is a Unicode type.

IRC doesn't really have a unified character encoding. Also, the response might have control characters
for rendering colors. The LIST command is a very good example of this. The output of the LIST command
can be used to experiment with character encodings and control characters.

For efficiency and accuracy, it might be wise to use the ByteString type instead of the String type. The ByteString type has a Word8 variant which allows interpretation of the IRC response as a raw sequence of bytes.