As for any other good tool that is respected, also for JointyC it has been introduced an Hello World! tutorial.

## Target of this tutorial
The target is to become more familiar with the basic functionalities of the library and to understand the most important logics that are behind it. In this tutorial there is no memory model definition, but only the definition of a very simple language and of an interpreter for it that shows how the tokens are processed by the semantic analyzer of JointyC.

## Language definition
The language that we are going to define, is very simple. It is composed only by three types of string :
1. The only-spaces strings and the empty string;
2. The strings "hello world", with or without spaces before and after each token;
3. The strings "hello world!", with or without spaces before and after each token;

Note: the strings "&nbsp;&nbsp;&nbsp;helloworld" and "helloworld&nbsp;&nbsp;&nbsp;!&nbsp;&nbsp;&nbsp;" must be valid.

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
The grammar should be clear: "hello" can be empty or, alternatively, it can contain at least the terminal tokens "hello" and "world" and the non-terminal token "exclamation", in this order; "exclamation" can be empty or, alternatively, it can contain only the terminal token "exclamation"; then we can prove that the strings "hello world!" and "hello world" without the exclamation mark, are both valid for our non-terminal "hello". "hello", being the first non-terminal to be defined in the grammar, is the axiom, that is the first non-terminal token that the parser will expect at start.

Now we can proceed with the creation of the interpreter.

## Semantic analysis
To do the semantic analysis of the "HelloWorld" language, we can create a new Java class "HelloWorldInterpreter" in the "jointyc.tutorial.helloworld" Java package, the same where we created the language specifics. This new class must implement the `jointyc.analysis.semantic.Interpreter` interface:
```
package jointyc.tutorial.helloworld;

import jointyc.analysis.semantic.Interpreter;

public class HelloWorldInterpreter implements Interpreter{
    //semantic actions go here
}
```
Now we can write the methods that will process our tokens.

Start with the terminal tokens:
```
public class HelloWorldInterpreter implements Interpreter{
        @TerminalToken(type="HelloWorld.hello")
	private void hello() {
		System.out.print("hello ");
	}
	
	@TerminalToken(type="HelloWorld.world")
	private void world() {
		System.out.print("world");
	}
	
	@TerminalToken(type="HelloWorld.exclamation")
	private void exclamation() {
		System.out.print("!");
	}

        //...non terminal token semantics follow...
```
To analyze the "hello" terminal token, we define a method with a name of our choice, that for our great fantasy we called "hello". It must be annotated with the @TerminalToken annotation, to which we indicate the terminal token type we want bind to the "hello" method. The token which we bind is "HelloWorld.hello". In doing this we add the prefix "HelloWorld." to the token name, that is the name of the language followed by a dot (remember `language: HelloWorld;` as first row of the "HelloWorld.jdl" file). We want take the token properties from the SyntaxTree structure, then we have no parameters for the method. We do not return any semantic result, but we do only a println on the standard output, then the return type of the method is `void`. We adopt the same logics to the "world" and "exclamation" tokens.

Now we define the semantics of the non-terminal tokens as follows:
```
public class HelloWorldInterpreter implements Interpreter{
	
	//...semantics of terminal tokens precede...

	//non empty non-terminal "hello" node
	@NonTerminalToken(ruleHead = "HelloWorld.hello", ruleProduction = {"!#"})
	private void nonEmptyHello() {
		System.out.println("the world has been greeted :-D");
	}

	//empty non-terminal "hello" node
	@NonTerminalToken(ruleHead = "HelloWorld.hello", ruleProduction = {"#"})
	private void emptyHello() {
		System.out.println("no greeting to the world :-(");
	}

	//empty "exclamation" node
	@NonTerminalToken(ruleHead = "HelloWorld.exclamation", ruleProduction = {"#"})
	private void emptyExclamation() {
		System.out.println("\ngreeting not enthusiastic :-(");
	}

	//non empty "exclamation" node
	@NonTerminalToken(ruleHead = "HelloWorld.exclamation", ruleProduction = {"$HelloWorld.exclamation"})
	private void nonTerminalHello() {
		System.out.println("\nenthusiastic greeting :-D");
	}
}
```

...TO COMPLETE...