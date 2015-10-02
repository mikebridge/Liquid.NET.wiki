Liquid.NET is a C# port of [Shopify's Liquid templating language](https://docs.shopify.com/themes/liquid-documentation/basics).

### For Designers
If you're a template designer who already knows Liquid, you should already know everything you need to know—the language should support everything that Liquid supports.  (Plus there are a few syntactic shortcuts to reduce the amount of Liquid you need for simple tasks.)

If you know a Moustache- or Handlebar-style templating language, you are most of the way there too.  See [Liquid.NET for Designers](https://github.com/mikebridge/Liquid.NET/wiki/Liquid.NET-for-Designers) for more information.

### For Developers
If you're a programmer, Liquid.NET makes it simple to:
- provide data to your template designers
- write extensions (filters, tags and blocks) without having to worry too much about Liquid.NET internals, security, or text parsing.

See [Liquid.NET for Developers](https://github.com/mikebridge/Liquid.NET/wiki/Liquid.NET-for-Developers) for more information on how to set up and use Liquid.NET.

### Extensibility
There are several things missing from Liquid that are on the roadmap....

One difference between Liquid.NET and Liquid is that Liquid.NET takes care of security for you.  There are no "Drops" to extend or interfaces to implement—Liquid.NET takes care of this for you.

### Liquid.NET or DotLiquid?

DotLiquid is a great project and has been around for a lot longer than Liquid.NET and is more mature.  There are two reasons why we switched to Liquid.NET—the first is that DotLiquid is not actively maintained, and has fallen out of step with Ruby Liquid.  But the second reason is that Ruby Liquid and DotLiquid share the limitation that they are grammarless parsers, and are therefore difficult to modify and extend.  Shopify is moving to a grammar-ed version of Liquid ([Liquid-c](https://github.com/Shopify/liquid-c)), and Liquid.NET is a similar attempt to follow suit.  

We wrote Liquid.NET as a more complete implementation of Liquid, and is built using a recursive-descent parser, so it is more robust, flexible and extensible.  