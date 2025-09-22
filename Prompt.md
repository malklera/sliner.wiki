This project began as a copy of [liner](https://github.com/peterh/liner) and I 
reordered it, change the code so it actually works with the new order, then 
change it to make what I actually wanted, a simple prompt with prefix text, it 
will work on linux, mac os and windows, nothing else.

> Liner is a command line editor with history. It was inspired by linenoise; everything 
> Unix-like is a VT100 (or is trying very hard to be). If your terminal is not 
> pretending to be a VT100, change it. Liner also support Windows.
> 
> Liner is intended for use by cross-platform applications. Therefore, the decision 
> was made to write it in pure Go, avoiding cgo, for ease of cross compilation. 
> Furthermore, features only supported on some platforms have been intentionally 
> omitted. For example, Ctrl-Z is "suspend" on Unix, but "EOF" on Windows. In the 
> interest of making an application behave the same way on every supported platform, 
> Ctrl-Z is ignored by Liner.
> 
> Liner is released under the X11 license (which is similar to the new BSD license).
