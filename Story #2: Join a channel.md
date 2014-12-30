## Join a channel (like #haskell) and receive messages sent in the channel and display messages in a chat window (read only)

### Message Encoding

Examining the output of the LIST command, it appears as though the best character encoding to use is UTF8.

### Message Formatting

The IRC protocol allows for messages to embed control codes which alter the formatting of the message:

ASCII Code | Function
-----------|---------
2          | Make following text bold
3          | Color following text \x03[Foreground] or \x03[Forground],[Background]
29         | Italic
31         | Underlined
22         | Swap foreground and background
15         | Reset formatting

The color codes are:

Code | Color      | Hex
-----|------------|----
0    | White      | 255, 255, 255
1    | Black      | 0, 0, 0
2    | Navy Blue  | 0, 0, 128
3    | Green      | 0, 128, 0
4    | Red        | 255, 0, 0
5    | Brown      | 128, 64, 64
6    | Purple     | 128, 0, 255
7    | Olive      | 128, 128, 0
8    | Yellow     | 255, 255, 0
9    | Lime Green | 0, 255, 0
10   | Teal       | 0, 128, 128
11   | Aqua Light | 0, 255, 255
12   | Royal Blue | 0, 0, 255
13   | Hot Pink   | 255, 0, 255
14   | Dark Gray  | 128, 128, 128
15   | Light Gray | 192, 192, 192
16   | White      | 255, 255, 255 

These message formatting codes must eventually be turned into GTK TextTag objects for rendering.
To facilitate this process, the message codes will be translated into an intermediate data structure:

Original message:

    ^B^C4,1-^C9{-{^C4@^C8@^B^C11 Welcome-^C8to ^C0#mIRC_Rainbow!!^C13... The ^C11FRIENDLIEST^C9 and most ^C8C^C10O^C11L^C13O^C7R^C4F^C15U^C9L ^C4Channel ^C8on ^C0DALnet!!^B^C8@^C4@^C9}-}^C4

Translated message: