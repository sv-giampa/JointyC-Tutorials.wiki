As for any other good tool that is respected, also for JointyC it has been introduced an Hello World! tutorial.

# Target of this tutorial
The target is to become more familiar with the basic functionalities of the library and to understand the most important logics that are behind it. In this tutorial there is no memory model definition, but only the definition of a very simple language and of an interpreter for it that shows how the tokens are processed by the semantic analyzer of JointyC.

# Language definition
The language that we are going to define, is very simple. It is composed only by three types of string :
1. The empty string;
2. The string "hello world";
3. The string "hello world!";
Between the tokens any amount of spaces can be inserted, also before the "hello" token or after the "!" token.

Let's go define the language. We can create our new project and then create the "HelloWorld.jdl" file into the "jointyc.tutorial.helloworld" Java package.
First of all, we indicate the name of the language:
`language: HelloWorld;`
Then we define its lexicon:
```
lexicon:{
	hello = /hello/$, "hello";
	world = /world/$, "world";
	exclamation = /!/$, "!";
	nonSkippable = /[^\s]/$;
}
```
We want skip only spaces, then are non-skippable all the characters except the spaces. So that we can define the nonSkippable token as above.

Finally, we define the grammar of the "HelloWorld" language:
```
grammar:{
	hello = $hello $world exclamation | #;
	exclamation = $exclamation | #;
}
```