# The `/gamerule` Command (how to use)

This mod has rewritten the `/gamerule` command, to be much more powerful.
You can now manipulate gamerules more, and change them in bulk.

## Getting gamerules

In vanilla, getting the value of a gamerule is done through `/gameurle <name>`.
The vanilla output only gives you the current value of the provided gamerule.

This mod rewrites the syntax to be `/gamerule get <name>`.
The new output gives you the current value, but also the default value.
You are also given a detailed description of the gamerule (if the gamerule's author has written one.)

## Setting gamerules

In vanilla, the command syntax is `/gamerule <name> <newvalue>`.
This mod rewrites it to be `/gamerule set <name> <value>`.
The output or function is exactly the same as in vanilla.

## Resetting gamerules

Running `/gamerule reset rule <name>` will reset the gamerule to its default value.
Running `/gamerule reset category <category_name>` will reset all the gamerules in the category.
Running `/gamerule reset all` will reset all gamerules to their default value.

## Listing gamerules

Running `/gamerule list category <category_name>` will list all gamerules in the provided category.
Running `/gamerule list all` will list all gamerules, with both the gamerule title and the camelCase name.

## Randomising gamerules

Booleans are randomised to `true` or `false`.
Integers are randomised within the boundaries that the value could be within.
Double is same as ints; all doubles' random values are also truncated.
Running `/gamerule randomise rule <name>` will randomise the gamerule to a random value.
Running `/gamerule randomise category <category_name>` will randomise all the gamerules in the category.
Running `/gamerule randomise all` will randomise all gamerules to a random value.

# Limitations:

The default values and the category/all commands only apply to gamerules either in vanilla (hardcoded),
or to gamerules added in this mod. All gamerules added by other mods will only support the following:

`/gamerule get <name>` (getting current value)
`/gamerule set <name>` (setting value)
`/gamerule randomise rule <name>` (randomising individual value)

unless your mod implements the API. (API documentation coming soon)!
