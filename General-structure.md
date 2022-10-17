
A list is composed of a first element (head) and a tail, which could be empty, and which is a list itself.
We are going to be looking at a linked list.

This is defined in [List.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Sources/List/List.swift)
We start with a class called List, whose Generic type parameter is specified as both Equatable and CustomStringConvertible.
The protocols are implemented as extensions, and used for testing. 
The class is defined as public, so that all problems, like P01 can be solved as independent extensions, implemented in separate swift files.
Class has one [designated initialiser](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html), initialised via Swift Arrays.
Class also has a convenience initialiser, with [varardic parameter](https://docs.swift.org/swift-book/LanguageGuide/Functions.html), for semantic ease.

The designated initialiser, sets the head, to be the fist element, in the array and the tail is whatever is left, as a List, and again referring to the same initialiser, with rest of the elements.

```
    init?(_ values: [T]) {
        guard let first = values.first else {
            return nil
        }
        head = first
        tail = List(Array(values.suffix(from: 1)))
    }
```

[ListTests.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Tests/ListTests/LIstTests.swift) has the tests related to the initialisers for this.

Now that, we have a class, towards finding the last-element, we follow a recursive strategy, by recursing until we find the tail to be empty.

```
    func last() -> T {
        tail == nil ? head : (tail?.last())!
    }
```

The tests in [ListP01Tests.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Tests/ListTests/LIstP01Tests.swift), just describe 3 different cases. 
* Two different types, one for integer, 
* another for string, with 
* one case with just one-element.
Please note, we still don't yet support empty-lists.

This is then followed for all problems.
The code-comments are brief and tests are useful to understand the context, better