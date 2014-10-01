All SAAS code (both library- and application-level) follow a standard coding style. This style is documented here.

The SAAS Style Guide is heavily inspired by the [Swerve Style Guide][1]. It differs in or expands upon capitalization, indentation, naming, function size, header size, and directory structure.

This is version 1.0 of the style guide.

# SAAS Style Guide

## Capitalization
All filenames and directory names will be capitalized. Variable, constant, function, task, and file names (with the exception of the main task) will be camelcase with the initial letter capitalized, e.g. `SomeImportantVariable`. Preprocessor variables will the written in all caps, with underscores separating words, e.g. `SOME_IMPORTANT_VARIABLE`.

## Indentation

All code shall be properly indented such that the scope can be immediately determined based on the indentation level. Indentation shall use smart tabs - that is, hard tabs (i.e. tab character) unless you need to align something, in which case you use hard tabs followed by an indeterminate number of spaces.

## Curly braces and argument parenthesis

Curly braces shall always be placed on their own line, properly indented to the same level as the line before. Argument parenthesis shall immediately follow the function name with no intermediate whitespace.

## Naming

Functions, constants, variables, tasks, and files will be descriptively named, so that the reader can figure out generally what it does by reading the name.

If a function or task is part of a library, it will be prefixed by the name of the library, followed by an underscore. For example, `LibraryName_Foobar()`. If the function or task is internal to the library, it shall follow the above rule, but it will be prefixed with an additional underscore, for example: `_LibraryName_Foobar()`.

## Function size

There is no hard rule about this. The general idea is: be smart. If it becomes difficult for a human to parse, you should break it up.

## Header file size

Header files shall contain a maximum of one library. There is no need to break up functions into their own files, but if the main file becomes unwieldy, this is not frowned upon.

## Header guards

All headers shall use header guards (aka `#ifndef` file wrapping).

## Directory structure

The repository-level directory structure shall follow the [standard SAAS directory layout][2].

## Comments

Comments are required in all parts of the code.

 [1]: http://ftc417.org/?q=content/swerve-robotics-ftc-code-style-guide
 [2]: https://github.com/saasrobotics/Libraries/wiki/Standard-SAAS-repository-layout
