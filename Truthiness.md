# Shopify Liquid vs. Liquid.NET
## Mostly The Same But Not Quite

Shopify's [basic definition of truthiness](https://docs.shopify.com/themes/liquid-documentation/basics/true-and-false) is fairly straightforward: `nil` and `false` are **FALSE** and everything else is **TRUE**.

However, Shopify liquid comes with a proliferation of ad-hoc comparisons, many of which violate the principle of Least Surpise.  For example, some comparisons will act differently [depending on which Ruby libraries are enabled](https://github.com/Shopify/liquid/issues/589#issuecomment-108468135), meaning that liquid code is not portable from one environment to another.  Also, some comparisons will return a value which is [neither true nor false](https://github.com/Shopify/liquid/issues/609).  Some comparisons are [inconsistent when compared with nil](https://github.com/Shopify/liquid/issues/642).  Some comparisons [depend on underlying implementations](https://docs.shopify.com/themes/liquid-documentation/basics/types#empty-drop) of the object being compared.   depending on whether a method is missing in some object).  Worse, comparisons [may return different results depending on whitespace around the comparison operator](https://github.com/Shopify/liquid/issues/635).  Also, there's a difference between variables which are unset and return something called an `EmptyDrop` (i.e. "truthy" but "empty"), and values that are `nil` ("not truthy" but "not empty" either).

# Liquid.NET 

Ultimately, Liquid.NET is mostly compatible with Shopify Liquid, but simplifies the rules to make life easier for Designers and Developers.

Firstly, all variables in Liquid.Net are either `string`, `numeric`, `boolean`, `collection`, `hash`, `date` or the special `range` type.  A variable can be `nil`.  There's no such thing as a "Drop" or any sort of custom object—any object-like thing you encounter will be a `hash`.  Unset values are `nil`.

The simplest comparison just checks for the truthy value of an object, i.e. whether it's `nil` or `false`.

```liquid
{% if '1' %}truthy{% else %}falsy{% endif %} 
  --> truthy
{% if false %}truthy{% else %}falsy{% endif %} 
  --> falsy

```

Comparing two values with `==` will check to see if the **type** and **value** are the same.

```liquid
{% if 3 == 3 %}truthy{% else %}falsy{% endif %} 
 --> truthy
{% if 3 == '3' %}truthy{% else %}falsy{% endif %} 
 --> falsy
```

Some keywords in ActiveSupport-enhanced Shopify Liquid are `empty`, `blank`, `present` and `nil`.  You can check to see if a variable IS empty, blank, present or nil by using the comparison operator.  To be clear, `{% if x == empty %}` does not mean *if value x equals the value empty*, instead it means *if value x is empty*.  You might have noticed some people using the Ruby-ish syntax `{% x.empty? %}`, `{% x.blank? %}`, or `{% x.present? %}`.  

In Liquid.NET, the "?" operators work exactly as do the equivalent "double equals" operators, and they operate on all values.

# empty, blank, present, nil

The `empty`, `blank`, `present` operators return `true` in the following cases:

- `empty`: Returns true if a value is `nil`, or 
