# Coding Standard for Emvicy3

This document describes the PHP conventions found in `application/library/*`. Emvicy contains newer as well as older and generated files. When making changes, the pattern used by the component being edited takes precedence; new code should apply the conventions below consistently.

## Table of Contents

- [Files, classes, and namespaces](#files-classes-and-namespaces)
- [Methods](#methods)
- [Naming conventions](#naming-conventions)
- [Braces](#braces)
- [Indentation](#indentation)
- [Blank lines](#blank-lines)
- [PHPDoc and types](#phpdoc-and-types)

## Files, classes, and namespaces

- A PHP file usually contains one main class, interface, or trait. The filename matches the type name exactly, including capitalization; for example, `Application.php` for `MVC\Application`.
- The namespace follows the directory structure under `application/library`. For example, `MVC\MVCAbstract\AbstractRouteConcrete` is in `MVC/MVCAbstract/AbstractRouteConcrete.php`.
- Type names use PascalCase: `Application`, `AbstractRouteConcrete`, `TraitDbInit`.
- Abstract classes in existing components often use the `Abstract` prefix; interfaces use `Interface`; traits use `Trait` in some components. These prefixes are part of Emvicy's existing naming scheme.
- Declarations are explicit: `abstract class`, `interface`, and `trait`. Class members declare their visibility (`public`, `protected`, or `private`).
- Existing files usually include a PHP file header with the filename, package, copyright, author, and license. For a new file, follow the header used by the closest related type and adjust it accurately.

## Methods

- Methods are usually named in lowerCamelCase, such as `initSession()` or `recursiveFind()`.
- Emvicy also has established API and generator names that use underscores or uppercase letters, including `get_MVC_*()`, `set_aRoute()`, and HTTP methods such as `GET()`. Preserve the existing scheme when extending these APIs.
- Constructors are named `__construct()`. Magic methods retain the names and signatures required by PHP.
- Visibility comes before `static` and the function name, for example, `public static function initSession()`.
- Use native parameter and return type declarations where the existing API allows them. Optional values have default values; nullable types should reflect whether `null` is actually allowed.
- Names should describe the purpose and contents. Use concise but meaningful names for local logic, and do not casually rename existing identifiers.

## Naming conventions

Emvicy mostly uses descriptive prefixes that indicate an identifier's type or role. These prefixes are part of the project conventions and should be preserved in existing code.

| Prefix | Common meaning | Example |
| --- | --- | --- |
| `s` | String | `$sRoute`, `$sMessage` |
| `i` | Integer | `$iIndex`, `$iLimit` |
| `b` | Boolean | `$bInit`, `$bReverse` |
| `a` | Array | `$aConfig`, `$aRoute` |
| `o` | Object | `$oSession`, `$oDTValue` |
| `m` | Mixed or loosely specified value | `$mValue`, `$mData` |
| `f` | Floating-point number | `$fMicrotime` |
| `c` | Callable / closure | `$cClosure = function() {…}` |
| `r` | Resource | `$rFile = fopen("test.txt", "w");` |
| `h` | Handle | `$hCurl = curl_init();` |
| `e` | Enum value | `$eRequestMethod` |

Variables, parameters, and properties begin with `$`. Local and instance identifiers generally use the prefix scheme followed by a meaningful name. Constants are written in uppercase, often with underscores, for example `CASE_LOWER` or `DTHASH`. Follow the local pattern where existing constants differ.

## Braces

- Braces for classes, interfaces, traits, methods, and control-flow statements usually start on a new line (Allman style):

  ```php
  if (true === $bEnabled)
  {
      runTask();
  }
  ```

- For closures, the opening brace goes on the same line as the parameter list:

  ```php
  $cClosure = function (string $sValue) {
      return trim($sValue);
  };
  ```

- `else`, `elseif`, and `catch` follow the closing brace on a new line. Use braces for control-flow blocks even when they contain only one statement.
- For anonymous classes, attributes, and multi-line function calls, follow the syntax and layout of the surrounding file.

## Indentation

- Standard: four spaces per level.
- Older and generated classes may use tabs or other formatting. Do not reformat existing sections solely for consistency; follow the immediate surrounding code when making a focused change.
- Indent contents inside classes, methods, control-flow blocks, and closures by one level.
- Align multi-line argument lists and arrays so their elements are easy to scan. Use named arguments where they are already part of the pattern in that component.

## Blank lines

- Leave a blank line between namespace imports and the type declaration.
- Separate properties, methods, and logically distinct class sections with blank lines. Place PHPDoc immediately above the element it documents.
- Leave a blank line before a control-flow statement and after its completed block when other statements follow in the same block. Do not put a blank line between the condition and its opening brace.
- Do not add a blank line immediately after an opening brace or immediately before a closing brace unless the surrounding section deliberately uses that layout.
- Avoid blank lines inside a multi-line signature or a single logical expression if they make its structure harder to follow.

## PHPDoc and types

- Use `/** ... */` PHPDoc blocks to describe parameters, return values, exceptions, and examples when that information is relevant to the API or its use.
- PHPDoc should complement native types, not contradict them. Specify array element types, for example `array<array-key, mixed>`, or a narrower type when supported by the implementation.
- `@param` tags must use the exact names of the actual parameters. Return types and nullable annotations must match the method's behavior.
- Document exceptions with `@throws` when they are part of the known behavior or are already documented in the relevant area.
- Follow the PHPStan configuration and the minimum level specified in `AGENTS.md`. Fix the underlying cause of errors; do not add type information solely to suppress a diagnostic.

