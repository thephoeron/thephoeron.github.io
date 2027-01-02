---
title: Common Lisp Projects
permalink: /common-lisp-projects/
---

# Common Lisp Projects

## EigenLisp

- [EigenLisp](https://github.com/EigenLisp): A new implementation of Common Lisp, designed for scientific computing.

## Quantum Computing

- OPEN-BLACKFIRE ([API Docs](https://thephoeron.github.io/open-blackfire/), [Repo](https://github.com/thephoeron/open-blackfire)): A vendor-agnostic quantum computing framework, in early development, with exact gates on a register of qubits.
- CL-PHOTONIC ([API Docs](https://thephoeron.github.io/cl-photonic/), [Repo](https://github.com/thephoeron/cl-photonic)): A photonic quantum computing framework that simulates programmable linear-optical processors.
- CL-DMRG ([API Docs](https://thephoeron.github.io/cl-dmrg/), [Repo](https://github.com/thephoeron/cl-dmrg)): An in-progress library of matrix product states for approximating one-dimensional quantum systems.
- CL-OQS ([API Docs](https://thephoeron.github.io/cl-oqs/), [Repo](https://github.com/thephoeron/cl-oqs)): A library for simulating open quantum systems in continuous time, with master equations, quantum trajectories and exact noise channels.
- QGAME ([API Docs](https://thephoeron.github.io/qgame/), [Repo](https://github.com/thephoeron/qgame)): Lee Spector's Quantum Gate and Measurement Emulator, from his book *Automatic Quantum Computer Programming* (2004), maintained here for convenience.

## Mathematics and Algebraic Data Types

- HYPERLATTICES ([API Docs](https://thephoeron.github.io/hyperlattices/), [Repo](https://github.com/thephoeron/hyperlattices)): A library of posets, lattices, hyperlattices, superlattices and their quantum forms as algebraic data types.
- CL-POWER-SERIES ([API Docs](https://thephoeron.github.io/cl-power-series/), [Repo](https://github.com/thephoeron/cl-power-series)): An in-progress library of formal power series over any coefficient ring, on a modernized SERIES kernel.
- CL-MODERN-SERIES ([API Docs](https://thephoeron.github.io/cl-modern-series/), [Repo](https://github.com/thephoeron/cl-modern-series)): An in-progress drop-in replacement for the SERIES library, on the kernel of CL-POWER-SERIES.
- CL-TIME-SERIES ([API Docs](https://thephoeron.github.io/cl-time-series/), [Repo](https://github.com/thephoeron/cl-time-series)): An in-progress time series data type with exact times, explicit gaps and lag operators.
- CL-P-ADIC ([API Docs](https://thephoeron.github.io/cl-p-adic/), [Repo](https://github.com/thephoeron/cl-p-adic)): An in-progress library of p-adic numbers that track their own precision.
- CL-CHANGEPOINT ([API Docs](https://thephoeron.github.io/cl-changepoint/), [Repo](https://github.com/thephoeron/cl-changepoint)): An in-progress library for detecting change points in time series, offline and online.

## Cryptography and Security

- CL-ISAAC ([API Docs](https://thephoeron.github.io/cl-isaac/), [Repo](https://github.com/thephoeron/cl-isaac)): An optimized version of Bob Jenkins' ISAAC-32 and ISAAC-64 cryptographic random number generators.
- CL-PQC ([API Docs](https://thephoeron.github.io/cl-pqc/), [Repo](https://github.com/thephoeron/cl-pqc)): A library of NIST's post-quantum algorithms, ML-KEM, ML-DSA and SLH-DSA, native and portable, with no foreign code.
- CL-OPENPGP ([API Docs](https://thephoeron.github.io/cl-openpgp/), [Repo](https://github.com/thephoeron/cl-openpgp)): An OpenPGP library to sign, verify, encrypt and decrypt, native and portable, with no GnuPG or foreign code.

## Protocols

- PROTOCOL-BETA ([Repo](https://github.com/thephoeron/protocol-beta)): A planned Protocol Buffers library, native and portable, with no `protoc` or foreign code.
- PROTOCOL-PHI ([API Docs](https://thephoeron.github.io/protocol-phi/), [Repo](https://github.com/thephoeron/protocol-phi)): A generic interface for defining virtual quantum systems, as part of OPEN-BLACKFIRE.
- PROTOCOL-OMEGA ([API Docs](https://thephoeron.github.io/protocol-omega/), [Repo](https://github.com/thephoeron/protocol-omega)): A planned library for defining REST API clients, by hand or from OpenAPI specifications.

## Restorations

- BABYLON ([API Docs](https://thephoeron.github.io/babylon/), [Repo](https://github.com/thephoeron/babylon)): A restoration of Jürgen Walther's AI Workbench, a knowledge engineering framework, from the CMU AI Repository.
- FMCS ([API Docs](https://thephoeron.github.io/fmcs/), [Repo](https://github.com/thephoeron/fmcs)): A restoration of the Flavors Meta-Class System, an alternative to CLOS and its MOP, from the CMU AI Repository.

## Testing

- CL-FALSIFY ([API Docs](https://thephoeron.github.io/cl-falsify/), [Repo](https://github.com/thephoeron/cl-falsify)): A test framework that treats every test as an experiment, a claim that seeded trials try to falsify.
- CL-API-LEDGER ([Repo](https://github.com/thephoeron/cl-api-ledger)): A checker that compares a library's public API between releases and finds the version bump it needs.
- CL-ASSAY ([Repo](https://github.com/thephoeron/cl-assay)): A property tester for the contracts of macros, compiler macros, `setf` places, printers and load forms.
- CL-FAILPOINTS ([Repo](https://github.com/thephoeron/cl-failpoints)): A fault-injection library that makes named places in your code fail on purpose.
- CL-INTERLEAVE ([Repo](https://github.com/thephoeron/cl-interleave)): A controlled scheduler that tests threaded code under many different, replayable interleavings.
- CL-RESIDUE ([Repo](https://github.com/thephoeron/cl-residue)): A detector of tests that leave global state behind, and of the tests they break.
- CL-FEATURE-MATRIX ([Repo](https://github.com/thephoeron/cl-feature-matrix)): A checker for `#+` and `#-` code that reads a system as each implementation would, without loading it.

## Utility Libraries

- BAPHOMET ([API Docs](https://thephoeron.github.io/baphomet/), [Repo](https://github.com/thephoeron/baphomet)): A library of extensible definition forms that support the packages-as-types convention.
- BIT-SMASHER ([API Docs](https://thephoeron.github.io/bit-smasher/), [Repo](https://github.com/thephoeron/bit-smasher)): A library for bit-vector arithmetic and conversions between bits, octets, integers, hexadecimal and octal.
- CL-CUNEIFORM ([Repo](https://github.com/thephoeron/cl-cuneiform)): A library for handling and parsing Unicode cuneiform signs, Sumerian and Akkadian, and their transliterations.
- CL-DATALOG ([API Docs](https://thephoeron.github.io/cl-datalog/), [Repo](https://github.com/thephoeron/cl-datalog)): A DSL for Datalog, the declarative logic programming language.
- CL-FIGLET ([API Docs](https://thephoeron.github.io/cl-figlet/), [Repo](https://github.com/thephoeron/cl-figlet)): A native rewrite of FIGlet that renders text as ASCII art in FIGlet and TOIlet fonts.
- CL-STRUCTURAL-DIFF ([API Docs](https://thephoeron.github.io/cl-structural-diff/), [Repo](https://github.com/thephoeron/cl-structural-diff)): A structural diff, patch and three-way merge for Lisp code that compares trees instead of lines.
- GENERALIZED-REFERENCE ([API Docs](https://thephoeron.github.io/generalized-reference/), [Repo](https://github.com/thephoeron/generalized-reference)): A single interface for reading and setting places in nested data, by any sequence of place identifiers.
- LET-OVER-LAMBDA ([API Docs](https://thephoeron.github.io/let-over-lambda/), [Repo](https://github.com/thephoeron/let-over-lambda)): A packaged version of the macros from Doug Hoyte's book *Let Over Lambda*, with community updates.
