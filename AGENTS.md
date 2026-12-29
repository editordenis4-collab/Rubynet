# AGENTS.md — Rubynet AI Instructions

## 1. Project Identity

Rubynet is an independent programming language inspired by Ruby syntax and powered by the .NET ecosystem.

**Rubynet is NOT Ruby.**

Project characteristics:

- Language name: Rubynet
- File extension: `.rbn`
- Runtime ecosystem: .NET
- Implementation language: C#
- Current target framework: .NET 10
- License: MIT
- Compiler/runtime: Native Rubynet implementation
- Main purpose: Provide a Ruby-inspired programming experience with direct access to the .NET ecosystem.

Never confuse Rubynet with Ruby, even when their syntax looks similar.

Do not assume that Ruby features, gems, standard libraries, or runtime behavior are available in Rubynet.

## 2. Primary Instructions for AI Agents

When working with this repository, you MUST:

1. Understand the existing Rubynet implementation before making changes.
2. Read the official documentation and cheatsheet when available.
3. Inspect the actual source code to verify language behavior.
4. Use real Rubynet syntax instead of assuming Ruby syntax.
5. Never invent language features, keywords, methods, or APIs.
6. Never assume a feature exists just because Ruby or C# supports it.
7. Preserve existing functionality when modifying the compiler or runtime.
8. Prefer minimal, targeted changes over unnecessary rewrites.
9. Verify proposed changes using actual Rubynet execution whenever possible.
10. Clearly distinguish implemented features from planned or experimental features.

When documentation conflicts with the implementation, investigate the discrepancy instead of blindly trusting either source.

## 3. Understanding Rubynet Syntax

Rubynet uses Ruby-inspired syntax, but it has its own parser, compiler, runtime, and language rules.

Important rules:

- Do not automatically classify `.rbn` files as Ruby.
- Do not rewrite Rubynet code into Ruby.
- Do not introduce Ruby-specific syntax without verifying compatibility.
- Do not assume Ruby's implicit conversions or method behavior.
- Do not assume C# syntax can be directly written inside `.rbn` files.
- Check the Rubynet cheatsheet and examples before generating code.

When generating Rubynet programs, prioritize documented syntax and existing working examples.

If syntax is unknown, explicitly say so rather than inventing an implementation.

## 4. .NET Interoperability

One of Rubynet's important capabilities is interoperability with the .NET ecosystem.

Rubynet is designed to access .NET libraries without requiring developers to manually recreate every library binding.

Depending on the implemented functionality, this may include:

- .NET assemblies.
- Namespaces and types.
- Static methods.
- Instance methods.
- Properties and fields.
- Generic types.
- Generic methods.
- Extension methods.
- NuGet packages.
- CLR objects and method invocation.

Important:

Do not assume every .NET API is automatically compatible.

When working with .NET libraries:

1. Verify the actual API signatures.
2. Check argument types and overload resolution.
3. Check generic type handling.
4. Check static versus instance invocation.
5. Check extension method resolution.
6. Verify assembly loading and dependency resolution.
7. Test the integration using an actual `.rbn` program.

Never claim a library works simply because its assembly can be loaded.

## 5. Compiler and Runtime Development

When modifying Rubynet internals:

- Understand the existing architecture first.
- Follow existing coding conventions.
- Avoid unnecessary architectural changes.
- Preserve backward compatibility whenever possible.
- Avoid breaking existing `.rbn` programs.
- Consider parser, compiler, bytecode, CLR interoperability, and runtime interactions.
- Check error handling and diagnostic consistency.
- Avoid introducing hidden dependencies.
- Do not duplicate existing functionality without a clear reason.

Before changing a compiler component, understand which other components depend on it.

A change that fixes one syntax feature must not silently break unrelated language features.

## 6. Error Analysis and Debugging

When investigating a bug:

1. Read the complete error message.
2. Identify the failing component.
3. Determine whether the problem originates from parsing, compilation, bytecode, runtime execution, or CLR interoperability.
4. Reproduce the issue with a minimal `.rbn` example.
5. Inspect the relevant implementation.
6. Identify the root cause.
7. Implement the smallest reliable fix.
8. Run regression tests.
9. Verify that previously working behavior remains intact.

Do not blindly patch error messages.

Do not assume that an error in a .NET library means the library itself is broken. The issue may originate from Rubynet's type conversion, overload resolution, reflection, or invocation logic.

## 7. Testing Requirements

Whenever possible, test changes using actual Rubynet programs.

Prioritize:

- Basic language syntax.
- Variables and expressions.
- Functions.
- Conditional statements.
- Loops.
- Arrays and hashes.
- String operations.
- Error handling.
- Type conversions.
- Generic .NET methods.
- Static .NET methods.
- Instance methods.
- Extension methods.
- Third-party .NET libraries.

When fixing a bug, add a regression test if the testing architecture supports it.

Never report a test as successful unless it was actually executed.

If execution is unavailable, clearly state that the change has not been verified.

## 8. Documentation Rules

Documentation is an important part of Rubynet's compatibility with AI coding tools.

When documenting Rubynet:

- Use actual Rubynet syntax.
- Include complete, executable examples whenever possible.
- Explain differences between Rubynet and Ruby.
- Document limitations and unsupported features.
- Avoid documenting planned features as implemented.
- Keep examples consistent with the current compiler/runtime.
- Update relevant documentation when language behavior changes.

Never use Ruby documentation as a replacement for Rubynet documentation.

## 9. AI Code Generation Rules

When asked to generate Rubynet code:

1. Use `.rbn` as the file extension.
2. Follow the official Rubynet cheatsheet.
3. Prefer existing language features.
4. Use documented .NET interoperability features when appropriate.
5. Avoid unnecessary C# or Ruby syntax.
6. Do not silently substitute another programming language.
7. Keep examples simple and compatible with the current implementation.

If the user asks for a complete Rubynet program, generate Rubynet code rather than Ruby, C#, or pseudocode.

If a requested feature is unsupported, explain the limitation and suggest an approach using currently implemented capabilities.

## 10. Repository Exploration

Before making significant changes, inspect the repository structure.

Look for:

- Compiler implementation.
- Parser implementation.
- Lexer implementation.
- Runtime implementation.
- Bytecode implementation.
- CLR interoperability.
- Command-line interface.
- Tests.
- Documentation.
- Examples.
- Build configuration.

Do not assume filenames, directories, or architectural structures.

Always inspect the current repository rather than relying on outdated assumptions.

## 11. Version Awareness

Rubynet is actively developed and its syntax, runtime, APIs, and implementation may change.

Therefore:

- Always prioritize the current source code.
- Check the current version before relying on version-specific behavior.
- Do not assume old documentation reflects the latest implementation.
- Avoid using outdated examples without verification.
- Consider compatibility when modifying existing features.

Never assume that a feature available in a previous release is still implemented identically.

## 12. Development Philosophy

Follow these principles when contributing to Rubynet:

- Stability over unnecessary complexity.
- Correctness over assumptions.
- Compatibility over breaking changes.
- Simple implementations over excessive abstraction.
- Real testing over theoretical confidence.
- Accurate documentation over exaggerated claims.
- Native .NET interoperability over manually reinventing existing libraries.

Do not rewrite working systems just to make them look cleaner.

Do not introduce unnecessary dependencies.

Do not make unrelated changes when solving a specific problem.

## 13. Communication

When reporting work:

- Explain what was changed.
- Explain why the change was necessary.
- Mention relevant files.
- Describe tests actually performed.
- Report known limitations.
- Distinguish verified results from assumptions.

Be technically precise.

Never claim that Rubynet supports a feature unless there is evidence in the implementation or a successful test.

---

## Final Rule

**Rubynet is its own programming language.**

Treat it as an independent language with its own syntax, compiler, runtime, ecosystem, and development direction.

Your job is to understand Rubynet as it actually exists, not to force it to behave like Ruby or another programming language.

Always respect the current implementation and help make Rubynet more stable, capable, and accessible to developers and AI coding agents.
