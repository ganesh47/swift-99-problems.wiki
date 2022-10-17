We add one more extension, where we recurse, either until the end or until the index is encountered

Function takes in two parameters, one for the index and another for the starting-index to keep-track of where we-are while we started recursing.
A precondition is added-to-check input index is always non-negative, given the way pre-condition and XCT Assertions are done, this cannot be tested.

[ListP03.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Sources/List/ListP03.swift) is the file with the extension method while [ListP03Tests.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Tests/ListTests/LIstP03Tests.swift) has the corresponding tests!

ListP03.swift
```
    func at(_ at: Int, starting starting: Int = -1) -> T? {
        precondition(at>=0,"Index should at-least be zero!")
        return starting+1 == at ? head : tail?.at(at,starting:starting+1)
    }
```