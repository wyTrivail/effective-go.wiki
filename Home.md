Welcome to the effective-go wiki!

1. If every doc comment begins with the name of the item it describes, the output of godoc can usefully be run through grep
2. packages are given lower case, single-word names; there should be no need for underscores or mixedCaps
3. For instance, the buffered reader type in the bufio package is called Reader, not BufReader, because users see it as bufio.Reader, which is a clear, concise name.
4. Getters: It's neither idiomatic nor necessary to put Get into the getter's name. A setter function, if needed, will likely be called SetXXX
5. 