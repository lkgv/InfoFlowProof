
# Lattice-Based Secure Information Flow Verifier in Agda

## 1. Project Overview

In this work, we presents the design, implementation, and formal verification of a lattice-based secure information flow verifier. We begin by defining a simple imperative language, named BabyLang, complete with its operational semantics. Based on the principles of lattice theory, we establish a type system for security level evaluation to statically analyze programs written in BabyLang. This system computes the security level of expressions and statements to identify both explicit and implicit illegal information flows. A verification function, \texttt{accept}, is introduced to certify whether a program adheres to the defined security policy. Finally, we provide the formal proof of the verifier's correctness. By leveraging the concept of non-interference, we prove that a program is certified by our verifier if and only if it satisfies the non-interference property for any given security level.


For a detailed theoretical background, language definition, and an in-depth explanation of the proofs, please refer to the accompanying report:
[**doc/Final_Report__A_Proof_of_A_Lattice_Based_Secure_Information_Flow_Verifier.pdf**](./doc/Final_Report__A_Proof_of_A_Lattice_Based_Secure_Information_Flow_Verifier.pdf)

## 2. How to Use

You can interact with it using the Agda type checker to verify its correctness and test the verifier on new programs.

### Prerequisites

1.  **Agda**: You need to have the Agda compiler and mode for your editor installed. You can find installation instructions [here](https://agda.readthedocs.io/en/latest/getting-started/installation.html).
2.  **Agda Standard Library**: This project depends on the Agda standard library. Make sure it is installed and configured correctly.

### Interacting with the Proof

1.  **Load the File**: Open `Proof.agda` in your editor and load it using the Agda command `C-c C-l`. If there are no errors, the entire file will be highlighted, indicating that all definitions are well-typed and all proofs are correct.

2.  **Testing the Verifier**: You can write your own `BabyLang` programs and see if they are accepted by the `accept` function.



