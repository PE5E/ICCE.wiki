In the real world:
* If possible, #include in source files, not in header (localize)
* Header files only need includes that are used in the header file
* Avoid namespaces

[Read more](http://www.eventhelix.com/realtimemantra/HeaderFileIncludePatterns.htm)

In this course, when using internal header (.ih) files
* Feel free to use namespaces even in header file
* #include  everything in .ih
* (only) include header file in every source

[Read more](https://www.icce.rug.nl/edu/1/hints.shtml)