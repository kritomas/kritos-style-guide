# Kritos Coding Style

This is a description of the style I (should) write my code with. Mostly to help me stop changing it every project.

# General

These rules apply everywhere, to every language.

## Indentation

Always indent with **tabs**, **never spaces**.

Align stuff by first indenting (with tabs) to the level of the thing you are aligning to, and then by adding spaces.

Basically, **Indent with tabs, align with spaces.**

## Naming convention

Types (eg. classes, C typedefs) should be named `Capitalised_Snake_Case`.

Constants should be named `UPPER_SNAKE_CASE`.

Everything else should be named `lower_snake_case`.

Refrain from using shortcuts (eg. `lsc` instead of `lower_snake_case`).

# C-Style

These rules only apply to C-Style languages.

## Blocks

**Use the Allman style**:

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

Furthermore, Languages usually allow blocks without curly-braces, so long as they only contain a single line. Do not do that:

```c
if (something) do_things(); // NO

if (something)
	do_things(); // NO

if (something)
{
	do_things(); // Correct
}
```

# SQL

These rules only apply to SQL.

TODO