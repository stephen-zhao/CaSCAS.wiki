This package contains all of the elements of the CaSCAS Language Internal Representation (LIR).

The LIR is a set of classes and objects that provide the final internal representation of the structures and behaviours that make up an executable piece of CaSCAS code. After passing through the lexer and parser, a generator will transform the syntax tree, made of ParseNodes, into LIR. This note details the components of LIR and their purposes. 

From a high level, LIR can somewhat be split into two domains: the program structure data, in the form of a LIR tree, and the runtime data, in the form of Contexts. This allows the LIR to dynamically evaluate programmed expressions, which makes it very versatile with respect to manipulations and performing operations on the code itself.


# The Object Hierarchy

There is a Scala trait/class hierarchy that implements the components of the object hierarchy used by LIR. A root trait Object contains declarations for behaviour common to all objects used by LIR. From Object stem three branches of object kinds: Identifiers, Literals, and Exprs.

The generated LIR tree looks very similar to the original syntax tree because it needs to store structural information on the original code. From this perspective, LIR Literals are analogous to parsed TerminalNodes, and LIR Exprs are analogous to parsed NonTerminalNodes. Identifiers are a bit quirkier because they directly involve a Context, the other main aspect of LIR.

There are _currently_ three behaviours that must be implemented for all LIR Objects:

* a type checking method, to produce a Boolean indicating whether the given type and the type of the object match or not, with respect to a Context: `checkType(ctx: Context, tpe: TypeIdentifier): Boolean`
* a type inference method, to produce the type of the object with respect to a Context: `inferType(ctx: Context): Option[TypeIdentifier]
* an evaluation method, to produce the result of executing the object: `eval(ctx: Context): Evaluation`

## Literals

Literals can be thought of as the leaves of the LIR tree. Literals are the structural elements that have terminal type checking, type inference, and evaluation behaviours.