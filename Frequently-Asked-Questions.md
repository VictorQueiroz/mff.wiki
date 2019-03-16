## What is MFF?
MFF stands for Message Formatting Framework. It includes a type-language currently called btc and it is developed to help users (as myself) to format general-purpose messages easily providing as many tools as possible and ensuring a type safe and intuitive code to be maintained by a team.

## What is a container and a container type?
Container is an entity in MFF that contains data. The data is separated by name and type independently using what we call of container parameters. When you define a container you have the ability to define what parameters it contains. Each defined parameters must contain a type and a name, this is mandatory for all parameters.

## What templates are available in the language?
We currently have no core or standard to define default templates that are available for the language. But we do have some default templates like `Vector<T> (which is a list of any type)` and `Optional<T> (which makes any type optional)`.

## What is a schema file?
Schema file is the file where you define containers that will help you format your code.

## Why should I want to generate code?
It's not the recommended way. But the advantages of using it is that you're going to have type safe TypeScript classes that will not depend on any schema file to work with your data and it'll also include a `copy` method that will have an immutable behavior, very similar to Kotlin `copy` method available in [data classes](https://kotlinlang.org/docs/reference/data-classes.html).