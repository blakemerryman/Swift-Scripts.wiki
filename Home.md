
# Welcome to the Swift Scripts wiki!

This wiki serves as a general knowledge base for the [Swift Scripts Repository][ssr] and for using the Swift programming language to build command line tools and basic scripts.

If you'd like to become a collaborator or have suggestions, please contact [Blake Merryman][kbm].

If you'd like to see what we have in store for this project, see [The Plan][plan].


## Overview

All over the web, people are starting to write tutorials for scripting with Swift and there are pieces of the story all over the place. But no one has put them all together. That is the goal of this repository & wiki.

Swift scripting is a bit of a misnomer because at no point is a Swift file actually ever interpreted like a traditional scripting language. **Swift files are always compiled into a binary before running**. However, depending on the route you choose, you may or may not ever see that binary, which is part of where the "scripting"-feel comes in.

This is not an introduction to the Swift language. If you need a primer, see Apple's [official documentation][swift1] for more information.
  

## Prerequisites

All information in this wiki assumes that you are on a Mac running at least OS X Yosemite (v10.10.1) and Xcode 6.1.1 (with Command Line Tools installed) or that you have set up the appropriate aliases in your path and properly configured your development environment. See [this section][setup] for more information on the later.

Furthermore, despite needing to have Xcode installed, Xcode is not necessary (and indeed may be a hindrance) for most script/CLT development. Xcode only becomes beneficial when developing large, multi-file scripts/CLTs projects (primarily for code completion). 

Only tools needed:  

- Your choice of text editor
- Terminal.app



## The Terminal and Swift

There are four routes for running swift code from the command line:

1. [The REPL][repl], 
2. [Executing Inline][exec],
3. ["Interpreting" Scripts][intr], and
4. [Running Compiled Binaries][comp]

*See each method's page for more details.*


## Advanced Topics

- Accepting Arguments
- Adding a Swift Program to Your Path for Global Access
- Piping Programs Together

## Other Resources:

In this wiki:

- Developer Environment Setup for Older Versions of Xcode

From Apple:

- [The Swift Programming Language][swift1]
- [Using Swift with Cocoa and Objective-C][swift2]

From the web:

- [Practical Swift][pract] (blog)
- [Swift For Command Line Tools][sfclt] (presentation)

From Github:




<!---------- Sources & Links ---------->

[kbm]: https://github.com/blakemerryman/
[ssr]: https://github.com/blakemerryman/Swift-Scripts


<!-- Internal -->

[plan]: /theplan/
[repl]: /repl/
[exec]: /executing/
[intr]: /interpreting/
[comp]: /compiled/
[setup]: /setup/


<!-- External -->

[swift1]: https://developer.apple.com/library/prerelease/mac/documentation/Swift/Conceptual/Swift_Programming_Language/
[swift2]: https://developer.apple.com/library/prerelease/mac/documentation/Swift/Conceptual/BuildingCocoaApps/
[pract]:  http://practicalswift.com
[sfclt]:  https://speakerdeck.com/supermarin/swift-for-cli-tools

<!-- OTHER STUFF:

http://www.strathweb.com/2014/06/using-swift-general-purpose-scripting-language/

 -->
