Expressions in Liquid.NET can be grouped by parentheses, which is [not currently possible in liquid](https://github.com/Shopify/liquid/issues/138).

```liquid
    {% if (false and true) or true %}Result #1 is true{% endif %}
    {% if false and (true or true) %}Result #2 is true{% endif %}
```

`==> Result #1 is true`