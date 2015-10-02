# Differences from Shopify Liquid:

# Incompatibilities

Truth tests are slightly different between [Shopify Liquid and Liquid.NET](Truthiness).

There is no such thing as a "drop" or any other special class in the Liquid.NET context.  Anything that looks like an object is a `hash`.

# Additions

## Conditional Grouping
Liquid.NET can group `if` expressions using parentheses, which is [not currently possible in liquid](https://github.com/Shopify/liquid/issues/138). [[also](https://github.com/Shopify/liquid/issues/526)].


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

## Macros

You can define your own tags dynamically using the `macro` tag.

```liquid
{% macro echoargs arg1 %}
   You said "{{ arg1 }}"
{% endmacro %}
{% echoargs "HELLO" %}
==>
   You said "HELLO"
```


