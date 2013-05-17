
Preface: time to put stakes in the ground, make choices and get concrete.

Discussion of trade-offs, ethic to challenge false choices where they appear.

Discussion of name “Mute”, choice to continue with DREF 2.0 as a working title because it’s sufficiently bad.

Shane asked whether we’re building a dynamic or static programming language. We discussed what those two labels mean, and if either will apply to DREF across the board.

Prototype-based, class-based, static or dynamic?

Static vs Dynamic question simplified to ask whether or not we can add new executable code at runtime.

Shane asked if we will be pure Functional - we agreed that the answer is “no”.

We are enamored with certain aspects of Functional programming and want to facilitate it on the language and library levels for programmers who want it.

Answered the static vs dynamic question for now to say that we find the dynamic language features important to users, and therefore we need to support them as much as possible while still meeting our requirement of C-level performance.

We discussed representation of model-based code as being readable in a text editor and even somewhat editable. We of course may have to trade this off later, but let’s not do it right away.

We discussed how essential it is to support copy and paste, especially from websites, of model-based code.

We like the term: rich code

We discussed how one implication of model-based programming is that one can have different views to code.

First-class functions are important

We decided that all computation returns a value

LLVM as a machine language generator

We decided that we will have both an interpreter and a compiler, as does the JVM

We decided that every saved body of source code is executable (i.e. there are no syntax errors).

We discussed the idea that inheritance may be considered harmful, and if we want to encourage composition over inheritance.

Shane proposed that we tease out two aspects of inheritance: behavior (code reuse) and labeling (what am I)



