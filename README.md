# Lexical Analyzer and Parser Generator

A compiler front-end generator written in C++. Given token definitions as regular expressions and a context-free grammar, it builds a lexical analyzer and a predictive parser and uses them to analyse source programs.

This was a **team project** for a compilers course at Alexandria University (2024), built with [George Beshay](https://github.com/GeorgeBeshay) and [Mariam Aziz](https://github.com/MariamAziz0). It is a fork of the team repository [GeorgeBeshay/lexical-parser-builder](https://github.com/GeorgeBeshay/lexical-parser-builder).

![Compilers Project Design](https://github.com/user-attachments/assets/b9f76cd6-26d0-4b23-b074-b3bd91d138e7)

## How it works

- **Lexical analysis:** regular-expression token definitions are converted into an NFA, then a DFA and a transition table, which tokenise the input program.
- **Parsing:** the grammar is cleaned up (left-recursion elimination and left factoring), FIRST and FOLLOW sets are computed, and a predictive parsing table drives the parse.

## My contribution

- Regular-expression-to-NFA construction for the lexical analyzer.
- Grammar left-recursion elimination and left factoring for the parser.

## Tech stack

C++, CMake
