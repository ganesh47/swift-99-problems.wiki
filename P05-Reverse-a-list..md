We add one more extension, where we recurse,while we keep appending to tail, none is left , via the file [ListP05.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Sources/List/ListP05.swift)



```
public extension List {
    func append(_ item: T) -> List<T> {
        if let tail {
            self.tail = tail.append(item)
            return self
        } else {
            return List([head,item])!
        }
    }
}

public extension List {
    func reverse() -> List<T> {
        if let tail {
            return tail.reverse().append(head)
        } else {
            return List(head)!
        }

    }
}
```

There are 4 test cases in [ListP05Tests.swift ](https://github.com/ganesh47/swift-99-problems/blob/main/Tests/ListTests/LIstP05Tests.swift)
