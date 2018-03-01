Welcome to the effective-go wiki!

* If every doc comment begins with the name of the item it describes, the output of godoc can usefully be run through grep

* packages are given lower case, single-word names; there should be no need for underscores or mixedCaps

* For instance, the buffered reader type in the bufio package is called Reader, not BufReader, because users see it as bufio.Reader, which is a clear, concise name.

* Getters: It's neither idiomatic nor necessary to put Get into the getter's name. A setter function, if needed, will likely be called SetXXX

* Interfaces: one-method interfaces are named by the method name plus an -er suffix

* If: Mandatory braces encourage writing simple if statements on multiple lines

* Range: For strings, the range does more work for you, breaking out individual Unicode code points by parsing the UTF-8

* Switch: There is no automatic fall through, but cases can be presented in comma-separated lists. It's necessary to break out of a surrounding loop, not the switch, and in Go that can be accomplished by putting a label on the loop and "breaking" to that label.

* Named result parameters: The names are not mandatory but they can make code shorter and clearer: they're documentation.

* Map: To test for presence in the map without worrying about the actual value, you can use the blank identifier (_) in place of the usual variable for the value.

* Sprintf: don't construct a String method by calling Sprintf in a way that will recur into your String method indefinitely.

* Init function: init is called after all the variable declarations in the package have evaluated their initializers, and those are evaluated only after all the imported packages have been initialized.

* Pointer: The rule about pointers vs. values for receivers is that value methods can be invoked on pointers and values, but pointer methods can only be invoked on pointers.

* Blank identifier: To import the package only for its side effects, rename the package to the blank identifier.

* Concurrency: Go is a concurrent language, not a parallel one, and not all parallelization problems fit Go's model.

* Error: When feasible, error strings should identify their origin, such as by having a prefix naming the operation or package that generated the error. 