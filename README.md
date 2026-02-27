# Kritos Style Guide

This is a guide to the style I (should) write my code with. Mostly to help me stop changing it every project.

# General

These rules apply everywhere, to every language.

## Indentation

Always indent with **tabs**, **never spaces**, regardless of which your language of choice considers to be "correct".

Align stuff by first indenting (with tabs) to the level of the thing you are aligning to, and then complete by adding spaces.

Basically, **Indent with tabs, align with spaces. Your language doesn't get a say in this matter.**

## Naming Convention

Types (eg. classes, C typedefs) should be named in `Capitalised_Snake_Case`.

Constants should be named in `UPPER_SNAKE_CASE`.

Everything else, including functions and variables, should be named in `lower_snake_case`.

Refrain from using shortcuts (e.g. `lsc` instead of `lower_snake_case`), unless the meaning is very obvious (e.g. `i` for `index`).

## Variable Declaration

Don't declare multiple variables on the same line. This is especially important for pointer and reference types in C/C++.

## Comments

Don't comment on what the code does. That alone should already be obvious enough from the code itself. If it isn't, you're doing it wrong. Instead, comment on facts that aren't immediately obvious (eg. why this solution was chosen, when this other solution seems better).

Only exception is API documentation at the head of functions, classes, etc. In that case, there should be a short summary of what the **entire** thing does, what it is for, and how to use it, in a single comment (basically, Doxygen).

## File Formatting of Plaintext Files

Save your files with UTF-8 formatting.

End your lines with LF (POSIX-style).

End your files with a trailing newline.

Refrain from using non-ASCII characters (though the use of UTF-8 should make them okay, especially in comments).

## Team

**If your team uses different rules in your shared codebase, don't override them with these rules.** (Well, not intentionally, at least.)

# C-Style

These rules apply to C-Style languages.

## Blocks

**Use the Allman style.**

Block-confining curly braces should always be by themselves on a line, on the same level as the block they're in:

```c
if (something)
{
	do_things();
	if (something_else)
	{
		do_more_things();
	}
	else if (something_else2)
	{
		do_more_things2();
	}
}
else
{
	dont_do_things();
}
```

Furthermore, languages usually allow blocks without curly-braces, so long as they only contain a single line. Don't do that:

```c
if (something) do_one_thing(); // NO

if (something)
	do_one_thing(); // NO

if (something)
{
	do_one_thing(); // Correct
}
```

# C/C++

These rules only apply to C and C++.

## Pointers and References

Pointers and references should be declared with the asterisk next to the type, not the name:

```cpp
int* pointer;
int& reference; // C++ only
```

## Enums

Values in an enum should be named with a common prefix (ideally the enum's name).

# Significant Whitespace

These rules apply to languages with significant whitespace (e.g. Python).

## Indentation (again)

I can't stress this enough, **indent with TABS!**

This is especially important in languages with significant whitespace, where copy-pasted code indented with spaces could cause strange bugs caused by code being indented to the wrong level. Simply using tabs for indentation mitigates this, while still allowing everyone to configure indentation width according to taste.

# SQL

These rules only apply to SQL.

## Naming Convention

SQL keywords should be spelled in `UPPERCASE`.

Database objects (So everything created by `CREATE`) should be named in `Captialised_Snake_Case`. Additionally:

-	Tables should be named in plural.
-	Databases, domains, extensions, functions, roles, schemas, types and users can be named as per the needs of the project.
-	Everything else should be named in singular, with an affix denoting the object type (e.g. `*_Index` for indices).

Non-database objects (e.g. table columns, type attributes...) should be named in `lower_snake_case`. Additionally:

-	Functions can also be named in `lower_snake_case`, despite being a database object. This is to be more in-line with the naming convention for other languages.
-	Databases can also be named in `lower_snake_case`, despite being a database object. This is due to name case-sensitivity being wonky and requiring `"quoted identifiers"` at times.

Refrain from using `"quoted identifiers"` and from using SQL keywords as anything other than SQL keywords.
