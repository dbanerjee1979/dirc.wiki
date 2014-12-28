## Story #2. Join a channel (like #haskell) and receive messages sent in the channel and display messages in a chat window (read only)

### Character Encoding

Haskell's String type is actually a synonym for [Char], and Char is a Unicode type.

IRC doesn't really have a unified character encoding. Also, the response might have control characters
for rendering colors. The LIST command is a very good example of this. The output of the LIST command
can be used to experiment with character encodings and control characters.

For efficiency and accuracy, it might be wise to use the ByteString type instead of the String type. The ByteString type has a Word8 variant which allows interpretation of the IRC response as a raw sequence of bytes.
