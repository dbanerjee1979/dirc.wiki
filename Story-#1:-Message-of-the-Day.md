##Connect to an IRC server (like DALNet) with guest account and display the message of the day in a window

Use Functional Reactive Programming to implement the UI. Identified library which suits this purpose well:

http://hackage.haskell.org/package/reactive-banana-0.8.0.2

GTK support is not implemented. WX support is provided, but I'm having library conflicts between hkWX (which wants libwx version 2.9) and Ubuntu 14.04 (which as libwx version 3.0 in apt). I found an implementation someone posted on Github:

https://github.com/emonkak/reactive-banana-gtk/

But it is woefully out of date. I translated the code to modern reactive-banana, using reactive-banana-wx as a guide:

http://hackage.haskell.org/package/reactive-banana-wx-0.8.0.0/src/src/Reactive/Banana/WX.hs