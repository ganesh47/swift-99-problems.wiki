We add one more extension, where we recurse, until the end, while we keep track of the previous head, via the file [ListP02.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Sources/List/ListP02.swift)

We use default function parameter, with default value being nil, while adding prevHead as a parameter.
This helps semantic ease of calling same function, recursively

```
public extension List {
    func penultimate(_ prevHead: T? = nil) -> T? {
        tail == nil ? prevHead : tail?.penultimate(head)
    }
}
```

There are 3 test cases in [ListP02Tests.swift ](https://github.com/ganesh47/swift-99-problems/blob/main/Tests/ListTests/LIstP02Tests.swift)
* With a list having only one element, return nil as the penultimate value
* With a list having two integer elements, return the first as the penultimate value
* Finally a list having 3 string elements, returning the second as the penultimate value