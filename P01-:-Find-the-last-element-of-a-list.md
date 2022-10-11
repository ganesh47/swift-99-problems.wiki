#This is the first problem, we are tackling.

A list is either empty or it is composed of a first element (head) and a tail, which is a list itself.
We are going to be looking at a linked list.

This is defined in [List.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Sources/List/List.swift)
We start with a class called List, whose Generic type parameter is specified as both Equatable and CustomStringConvertible.
The protocols are implemented as extensions, and used for testing. 
The class is defined as public, so that all problems, like P01 can be solved as independent extensions, implemented in separate swift files.
Class has one [designated initialiser](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html), initialised via Swift Arrays.
Class also has a convenience initialiser, with [varardic parameter](https://docs.swift.org/swift-book/LanguageGuide/Functions.html), for semantic ease.


ListTests.swift has the tests related to the initialisers for this.
