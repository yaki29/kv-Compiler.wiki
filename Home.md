# kvCompiler
## What is our target
A successful outcome would be a compiler which compiles kv code into python code. The compiler should be modular and extensible so that we can continue to improve the kv language. The compiler should have the common debug/optimization options. The compiled code should also be human readable so issues could be traced back to the original kv code. The compiler should also be a drop in replacement for the current KV runtime compiler, and would require extensive testing.
## What is a compiler
A compiler is a computer program (or a set of programs) that transforms source code written in a programming language (the source language) into another computer language (the target language). It might include debugging and optimization as well. Here in this case the source language would be kv-lang and the target language would be python. 
## Some points to ponder
* Current compiler does Lexical, Syntax and Semantic analysis but if we generate the pre-compiled code it does not have to re-evaluated and bind the rules.
* Current compiler now just does the front end part of a compiler(analysis' mentioned above), its backend part (Optimization and target code generation)is supposed to be written.
* An error handler is supposed to be optimized so that compiler(optimizer) can itself tell where it is facing the problem or if necessary abort the compilation and tell exactly where it faced a problem so that the user can report the issue in a better way with better understanding.(like when you do like this `size_hint: self.size` it gives _"long int too large to convert to float"_ instead of telling exactly where you have done this mistake.
## Optimization
* Widgets defined but not used anywhere else could be safely removed.
* Widgets that are getting totally hidden by some other widget can be removed.(Can be done using their properties  like size, opacity, positions etc.
* A widget defined again and again with redefining of its properties can be converted to a [macros](https://en.wikipedia.org/wiki/Macro_(computer_science)) as done by most of the compilers.
## Improvements in the proposal
* It will definitely consist of an optimization/debug option, one more option can be added further which recursively compiles all the files in the working directory, so that user doesn't have to sit and compile all the files of his kivy-project.
* What if user just wants to compile some of the custom kv files, he/she can just enter the file names using a space between them it will identify the multiple files and compile them one by one. That will make the compiler more handy.