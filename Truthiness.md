# Shopify Liquid vs. Liquid.NET: Mostly the Same

Shopify's [basic definition of truthiness](https://docs.shopify.com/themes/liquid-documentation/basics/true-and-false) is fairly straightforward: `nil` and `false` are **FALSE** and everything else is **TRUE**.

However, Shopify liquid comes with a proliferation of ad-hoc comparisons, many of which violate the principle of Least Surpise.  For example, some comparisons will act differently [depending on which Ruby libraries are enabled](https://github.com/Shopify/liquid/issues/589#issuecomment-108468135), meaning that liquid code is not portable from one environment to another.  Also, some comparisons will return a value which is [neither true nor false](https://github.com/Shopify/liquid/issues/609).  Some comparisons are [inconsistent when compared with nil](https://github.com/Shopify/liquid/issues/642).  Some comparisons [depend on underlying implementations](https://docs.shopify.com/themes/liquid-documentation/basics/types#empty-drop) of the object being compared.   depending on whether a method is missing in some object).  Worse, comparisons [may return different results depending on whitespace around the comparison operator](https://github.com/Shopify/liquid/issues/635).  Also, there's a difference between variables which are unset, return something called an `EmptyDrop`, and values that are `nil`.

# Liquid.NET 

Liquid.NET is mostly compatible with Shopify Liquid, but with standardized comparisons.

Firstly, all values in Liquid.Net are either `string`, `numeric`, `boolean`, "collection", "hash", "date" or "range".  A variable can be `nil`.

The simplest comparison is this:
```liquid
{% assign x = '1'%}{% if x %}truthy{% else %}falsy{% endif %} 
   --- 
```
