# Differences from Shopify Liquid:

# Incompatibilities

Truth tests are slightly different between [Shopify Liquid and Liquid.NET](Truthiness)

# Additions

Liquid.NET can group `if` expressions using parentheses, which is [not currently possible in liquid](https://github.com/Shopify/liquid/issues/138).


```liquid
    {% if (false and true) or true %}Result #1 is true{% endif %}
    {% if false and (true or true) %}Result #2 is true{% endif %}
```

`==> Result #1 is true`

You can negate an expression with `not`:

```liquid
    {% if not false %}Not false is true.{% endif %}
```

`===> Not false is true.`

Liquid.NET does not throw errors to the caller.  By default it will try to recover, and render errors into the final version.  (You will be able to get a List of them---this is a TODO item.)  

In Standard Liquid, using a filter that doesn't exist will fail silently by default.  In Liquid.NET, referencing an undefined filter will throw an error:

*Standard Liquid*

```liquid
    {{ 1 | add: 1 }}
```
`===> 1`

*Liquid.NET*

```liquid
    {{ 1 | add: 1 }}
```
`===> Unknown filter: 'add'`

## Parsing

Parsing is stricter in Liquid.NET. Liquid.NET will give you an error when:

1) A `break` or `continue` tag occurs outside of a for loop
2) A variable name is invalid e.g. `{% assign 123 = 'bar' %}`
3) A range has an extra dot e.g. `{% for i in (1...5) %}`...
...

## Edge Cases:

`truncate`: Rendering very short strings is slightly different.

# Differences from Dotliquid

the `plus` filter converts strings to numbers before adding them, rather than concatenating them.