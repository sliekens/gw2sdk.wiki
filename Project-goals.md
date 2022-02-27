## Problem statement

The Guild Wars 2 API is an out-of-process dependency that is accessed over a network. There are many things to consider when working with out-of-process dependencies: availability and interoperability just to name a few. Abstracting away the network is a delicate dance between simplicity and correctness. Marshalling objects from text is [not a well-defined engineering problem][complexity-of-json].

Writing the code to fetch data from an HTTP API is boring but at the same time non-trivial (easy to do, hard to do right). The result is that programmers quickly settle for something that works and fail to consider all technical aspects that can lead to failures down the road.

## Project goals

The goal of this project to solve at least one of those problems: **interoperability**.

1. By providing methods to fetch the data
2. By returning data structures that are easy to consume
3. By converting HTTP errors to typed exceptions
4. By always tracking schema changes and providing new packages accordingly

In other words, it allows you to access the Guild Wars 2 API with less code and more confidence.

### Caveats

This project attempts to hide the transport protocol but not the transport layer itself. This is an important distinction: we do not pretend that the network isn't there, we only provide high-level constructs to deal with it. You must configure the network at application startup. (Samples are provided.) If the host is unreachable, you will notice in the form of an exception.

[complexity-of-json]:https://web.archive.org/web/20210323201150/https://einarwh.wordpress.com/2020/05/08/on-the-complexity-of-json-serialization/