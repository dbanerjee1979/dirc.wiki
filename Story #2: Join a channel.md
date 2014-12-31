## Join a channel (like #haskell) and receive messages sent in the channel and display messages in a chat window (read only)

### Message Encoding

Examining the output of the LIST command, it appears as though the best character encoding to use is UTF8.

### Message Formatting

The IRC protocol allows for messages to embed control codes which alter the formatting of the message:

ASCII Code | Function
-----------|---------
0x0002     | Make following text bold
0x0003     | Color following text \x03[Foreground] or \x03[Forground],[Background]
0x001D     | Italic
0x001F     | Underlined
0x0016     | Swap foreground and background
0x000F     | Reset formatting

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

    [Bold, Foreground 4, Background 1, Text "-", Foreground 9, Text "{-{", Foreground 4, Text "@", Foreground 8, Text "@", Bold, Foreground 11, Text "Welcome-", Foreground 8, Text "to ", Foreground 0, Text "#mIRC_Rainbow!!", Foreground "13", Text "... The ", Foreground 11, Text "FRIENDLIEST", Foreground 9, Text " and most ", Foreground 8, Text "C", Foreground 10, Text "O", Foreground 11, Text "L", Foreground 13, Text "O", Foreground 7, Text "R", Foreground 4, Text "F", Foreground 15, Text "U", Foreground 9, Text "L ", Foreground 4, Text "Channel ", Foreground 8, Text "on ", Foreground 0, Text "DALnet!!", Bold, Foreground 8, Text "@", Foreground 4, Text "@", Foreground 9, Text "}-}", Foreground 4]