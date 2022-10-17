We add one more extension, where we recurse, until the end, while we keep track count, via the file [ListP04.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Sources/List/ListP04.swift)

We use default function parameter, with default value being 0
This helps semantic ease of calling same function, recursively

```
public extension List {
    func length(_ at: Int=1) -> Int {
         if let length = tail?.length {
             return length(at + 1)
         }
        return at
    }
}
```

There are 4 test cases in [ListP04Tests.swift ](https://github.com/ganesh47/swift-99-problems/blob/main/Tests/ListTests/LIstP04Tests.swift)
* With a list having 3 elements, return 3 as length
* With a list having 1 element, return 1 as length
* With a list having 1 string elements, returning 1 as length
* With a list having 2 string elements, returning 2 as length