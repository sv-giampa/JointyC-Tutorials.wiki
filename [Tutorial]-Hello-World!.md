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
class HelloWorldInterpreter implements Interpreter{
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
class HelloWorldInterpreter implements Interpreter{
	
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
	private void nonEmptyExclamation() {
		System.out.println("\nenthusiastic greeting :-D");
	}
}
```
We want print:
1. a message when a greeting to the world is present;
2. a message when a greeting to the world is not present;
3. a message when the greeting to the world is enthusiastic (there is a "!");
4. a message when the greeting to the world is not enthusiastic (there is not a "!");

To achive the targets we define four methods that must be annotated with the @NonTerminalToken annotation.

To detect if the greeting is present, we annotate the `nonEmptyHello` method specifying that the actual production must be non-empty, by using the special sequence "!#". If the greeting will be present, this method will be called by the semantyc analyzer of JointyC, printing the message "the world has been greeted :-D".

If the greeting is not present during compilation, the semantic analyzer will call the `emptyHello` method, annotated specifying that the actual production must be null to call this method, by using the special symbol "#".

The same logics are used for the non-terminal token "exclamation".

## The compiler façade
To get a final class that represent a finite compiler for the HelloWorld language, we can define a façade, that is a class which creates a StandardCompiler from the "HelloWorld.jdl" file and the `HelloWorldInterpreter` class. The façade will expose only a public constructor and a public method used to compile the source strings of the language:
```
package jointyc.tutorial.helloworld;

import java.io.IOException;

import jointyc.analysis.StandardCompiler;
import jointyc.analysis.parser.exception.UnexpectedSymbolException;
import jointyc.analysis.semantic.exception.SemanticException;
import jointyc.jdlc.JdlCompiler;

public class HelloWorldCompiler {
	
	private StandardCompiler compiler;
	
	public HelloWorldCompiler() {
		JdlCompiler jdl = new JdlCompiler();
		
		try {
			compiler = jdl.compileResource("HelloWorld.jdl", new HelloWorldInterpreter());
			return;
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (UnexpectedSymbolException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (SemanticException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		System.exit(-1);
	}
	
	public void compile(String source) throws UnexpectedSymbolException, SemanticException {
		compiler.compile(source);
	}
}
```
The constructor instantiate a JdlCompiler object, uses it to create the compiler, passing the *.jdl file resource path and an instance of the interpreter, then forget the JdlCompiler. The resulting StandardCompiler is saved as an instance variable that is accessed by the `compile(String)` method to compile the source strings.

## Conclusions
Now we can write a `main()` method that instantiates a HelloWorldCompiler object and uses it:
```
public static void main(String[] args) {
		HelloWorldCompiler compiler = new HelloWorldCompiler();
		
		try {
			System.out.println("test #1 - \"hello    world   !\"");
			System.out.print("greeting: ");
			compiler.compile("hello world   !");
			
			System.out.println();
			System.out.println("test #2 - \"hello world\"");
			System.out.print("greeting: ");
			compiler.compile("hello world");
			
			System.out.println();
			System.out.println("test #3 - \"\"");
			System.out.print("greeting: ");
			compiler.compile("");
			
			System.out.println();
			System.out.println("test #4 - \"    wow\"");
			System.out.print("greeting: ");
			compiler.compile("    wow");		//must throw an UnexpectedSymbolException
		} catch (UnexpectedSymbolException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (SemanticException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
```
where its output is:
```
test #1 - "hello    world   !"
greeting: hello world!
enthusiastic greeting :-D
the world has been greeted :-D

test #2 - "hello world"
greeting: hello world
greeting not enthusiastic :-(
the world has been greeted :-D

test #3 - ""
greeting: no greeting to the world :-(

test #4 - "    wow"
greeting: UnexpectedSymbolException [expected: ['hello']; found: "w"; line: 1; column: 5; position: 4]
	at jointyc.analysis.parser.StandardParser.parse(StandardParser.java:337)
	at jointyc.analysis.StandardCompiler.compile(StandardCompiler.java:57)
	at jointyc.tutorial.helloworld.HelloWorldCompiler.compile(HelloWorldCompiler.java:51)
	at jointyc.tutorial.helloworld.HelloWorldCompiler.main(HelloWorldCompiler.java:75)
```

Note the order of the messages that are printed during semantic analysis.
For example for test #1 we have:
1) the `main()` method prints "test #1 - \"hello    world   !\"\ngreeting: ";
then the interpreter prints:
2) "hello ", (`hello()` method has been executed);
3) "world", (`world()` method has been executed);
4) "!", (`exclamation()` method has been executed);
5) "\nenthusiastic greeting :-D", (`nonEmptyExclamation()` method has been executed);
6) "the world has been greeted :-D", (`nonEmptyHello()` method has been executed);

Finally, see the test #4. The parser detects that the source string is not valid for the specified grammar, then it reports an unexpected symbol, providing the unexpected symbol itself, the list of the possible expected symbols, the position of the error as a couple (line, column) and the position as character index. Obviusly all these details can be accessed through the object of type UnexpectedSymbolException caught by the user of the HelloWorldCompiler class, that in this case is a `main()` method.

...TO COMPLETE...