# unnuance

## What?
Experimental programming language

## Why?
Mostly started by wanting to learn how to leverage agents in software development

Agentic software development shifts priorities in language design and I wanted to learn something new

## When?
Not sure, bottlenecked by being token poor

## Should I use it?
No, at least not yet and looks like the blood language has already implemented most of the features so you should probably try that one

## Slop?
Probably, I am not an expert

## Speed?
Within +-10% of C and Rust in the usual trust me bro benchmarks currently

## Features
- Mutable value semantics with regions and arenas as the language’s memory model
- Rust-like surface syntax with MVS-specific linear, inout/borrow, effect, and scope constructs, strict canonical formatting, and no macros
- Layered escape hatches for aliasing
- Stackful tasks with a colorless surface and explicit suspend effects
- Fixed one-shot effects plus linear or affine capabilities
- Move-only dynamic containers with a scope allocator context and explicit override
- Explicit, nominal, algebraic type system
- Represent failures as values with exhaustive handling
- Use affine by default with linear opt-in
- Checked, nominal generics with monomorphized static dispatch and explicit dyn
- Built-in structural Send and Share properties plus ownership and region rules
- Rust-style closures with built-in FnOnce, FnMut, and Fn call traits, inferred captures, move, and region-checked borrowed captures
- Allocator-aware containers with source-hidden, type-level provenance and region-borrow arenas
- Cooperative cancellation with explicit cleanup, and panic unwinding to the task boundary
- Fixed effects with row polymorphism, explicit public signatures, and local inference
- Checked IR with cross-module monomorphization, a query-based incremental compiler, and explicit package interfaces
- Type-level provenance and authority contract with scope-only tasks, linear SPSC channels, off-stack blocking FFI, fixed stacks with probes, and a stable JSON diagnostic interface
- The compiler keys its work on content identities computed from resolved items, and caches results in one bounded store per user
- A package declares its architecture in its manifest, and the compiler enforces it
