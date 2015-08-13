Shopify's [basic definition of truthiness](https://docs.shopify.com/themes/liquid-documentation/basics/true-and-false) is fairly straightforward: `nil` and `false` are **FALSE** and everything else is **TRUE**.

However, Shopify comes with a proliferation of comparisons, some of which may or not be enabled (e.g. depending on whether activesupport is present, depending on whether you have an "empty drop", ).

Liquid.NET is mostly compatible with Shopify Liquid, but 