Liquid.NET is a C# port of [Shopify's Liquid templating language](https://docs.shopify.com/themes/liquid-documentation/basics).

### Quick Start

[Get started with Liquid](https://github.com/mikebridge/Liquid.NET/wiki/Quick-Start)

### For Designers
If you're a template designer who already knows Liquid, you should already know everything you need to know—the language should support everything that Liquid supports.  Plus there are a few syntactic shortcuts to reduce the amount of Liquid you need for simple tasks, like `macro`s.

Or, if you know a Moustache- or Handlebar-style templating language, you are most of the way there.  See [Liquid.NET for Designers](https://github.com/mikebridge/Liquid.NET/wiki/Liquid.NET-for-Designers) for more information.

### For Developers
If you're a programmer, Liquid.NET makes it simple to:
- provide data to your template designers
- write extensions (filters, tags and blocks) without having to worry too much about Liquid.NET internals, security, or text parsing.

See [Liquid.NET for Developers](https://github.com/mikebridge/Liquid.NET/wiki/Liquid.NET-for-Developers) for more information on how to set up and use Liquid.NET.

### Extensibility
There are several things missing from Liquid that are on the roadmap....

One difference between Liquid.NET and Liquid is that Liquid.NET takes care of security for you.  There are no "Drops" to extend or interfaces to implement—Liquid.NET takes care of this for you.

### Liquid.NET or DotLiquid?

DotLiquid is a great project and has been around for a lot longer than Liquid.NET and is more mature.  There are two reasons why we replaced DotLiquid with Liquid.NET.  The first is that DotLiquid has not been actively maintained for several years, and has fallen out of step with Ruby Liquid.  The second reason is that Ruby Liquid and DotLiquid share the limitation that they are grammarless parsers, and therefore difficult to modify and extend.  Liquid.NET has a grammar and uses [ANTLR4](http://www.antlr.org/)-generated parser in order to create a more maintainable code-base.
