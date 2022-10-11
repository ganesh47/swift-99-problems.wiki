# What is it?
[Swift packages](https://developer.apple.com/documentation/packagedescription) help create reusable code, organize it in a lightweight way, and share it across multiple projects.
They are very similar to libraries of reusable components of Swift, Objective-C, Objective-C++, C, or C++ code, one could use across multiple projects. They bundle source files, binaries, and resources in a way that’s easy to use in your app’s project.

# Why is swift-99-problems structured as a package ?

Fundamentally because, it's the smallest unit of component, which has no application tied to it.This more of a learning playground and hence package, seemed to make sense.

# How do you create a package ?

All you need is a swift file called, Package.swift, the `swift` cli can use this as a special file and do all things necessary to run tests or build package.
You'd basically be creating instances of [Package](https://developer.apple.com/documentation/packagedescription/package) class, in swift in that.

[Package.swift](https://github.com/ganesh47/swift-99-problems/blob/main/Package.swift) from the current project is an example.

A package states, the minimum required version of the swift-tools required to run/test the project.We are using `5.7` in our case.

A package can also state the supported Platform, on which the library/executable can be run/tested.Similar to stating, we need iOS version-X etc, if left unspecified, it will choose the oldest possible deployment target, using the `platforms` API.  

A package also states, what all Products, it would be building.The products could either be a library (as in our case) or an executable.

A package has dependencies, which are components, you could use via  GIT-URLs.These dependencies would package, necessary binaries, sources etc, required to build/run any of your code, that could use those. E.g. `PackageDescription` is a module, imported into the Package.swift file. That itself is part of the core-swift-runtime, and is used as a dependency.Given its part of the core-runtime, it is not being added as a dependency.
The Swift Package Manager performs a process called dependency resolution to figure out the exact version of the package dependencies that an app or other Swift package can use. The Package.resolved file records the results of the dependency resolution and lives in the top-level directory of a Swift package. If you add the Swift package as a package dependency to an app for an Apple platform, you can find the Package.resolved file inside your .xcodeproj or .xcworkspace.

A package also has Targets defined. Each target would build a binary, its very-similar to `Makefile` targets, viz like building shared-objects.
Each target contains a set of source files that Swift Package Manager compiles into a module or test suite.You can vend (short for vendor) targets to other packages by defining products that include the targets. A target may depend on other targets within the same package and on products vended by the package’s dependencies.

[Swift docs on PackageDescription](https://docs.swift.org/package-manager/PackageDescription/PackageDescription.html) is a rich official source of information, on more details around Package descriptions.

