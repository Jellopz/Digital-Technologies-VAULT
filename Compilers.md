**A compiler** is software that translates computer code written in one programming language (the _source language_) into another language (the _target language_).

The term usually refers to programs that translate source code from a high-level programming language into a lower-level language, such as assembly language, object code or machine code, to create an executable program.

## **Types of compilers**

There are several types of compilers that produce different forms of output:

- **Cross-compiler:** Produces code for a different processor architecture or operating system than the one on which the compiler itself runs.
    
- **Bootstrap compiler:** Often a temporary compiler used to build a more permanent or optimised compiler for a programming language.
    

## **Related software**

Several other types of software perform related translation tasks:

- **Decompilers:** Translate low-level code into a higher-level representation.
    
- **Source-to-source compilers (transpilers):** Translate code from one high-level programming language into another.
    
- **Language rewriters:** Transform the structure or form of expressions without changing the programming language.
    
- **Compiler-compilers:** Generate compilers or parts of compilers, often using reusable components to support multiple languages.
    

## **Compiler processes**

A compiler typically performs several operations, known as _phases_. Depending on the compiler, these may include:

1. **Preprocessing:** Processes source code before compilation.
    
2. **Lexical analysis:** Converts source code into a sequence of tokens.
    
3. **Parsing:** Analyses the structure of the code according to the language's grammar.
    
4. **Semantic analysis:** Checks whether the code follows the language's rules and has valid meaning.
    
5. **Intermediate representation:** Converts the program into an intermediate form for further processing.
    
6. **Code optimisation:** Improves the generated code's performance or efficiency.
    
7. **Machine-specific code generation:** Produces code for the target processor or platform.
    

These phases are generally implemented as separate, modular components to improve efficiency and correctness.

**Compiler correctness** is particularly important. Errors caused by incorrect compiler behaviour can be difficult to identify and resolve, so compiler developers invest significant effort in ensuring that the generated output behaves as intended.


![](https://www.youtube.com/watch?v=xLuKxomEUiQ)