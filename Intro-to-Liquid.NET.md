Liquid.NET is a C# port of [Shopify's Liquid templating language](https://docs.shopify.com/themes/liquid-documentation/basics).

### For Designers
If you're a template designer who already knows Liquid, you should already know everything you need to know—the language should support everything that Liquid supports.  (Plus there are a few syntactic shortcuts to reduce the amount of Liquid you need for simple tasks.)

If you know a Moustache- or Handlebar-style templating language, you are most of the way there too.  See [Liquid.NET for Designers](https://github.com/mikebridge/Liquid.NET/wiki/Liquid.NET-for-Designers) for more information.

### For Developers
If you're a programmer, Liquid.NET makes it simple to:
- provide data to your template designers
- write extensions (filters, tags and blocks) without having to know much about Liquid.NET internals

See [Liquid.NET for Developers](https://github.com/mikebridge/Liquid.NET/wiki/Liquid.NET-for-Developers) for more information on how to set up and use Liquid.NET.

### Extensibility
There are several things missing from Liquid that are on the roadmap....

One difference between Liquid.NET and Liquid is that Liquid.NET takes care of security for you.  There are no "Drops" to extend or interfaces to implement—Liquid.NET takes care of this for you.

### Why should I use Liquid.NET over DotLiquid?

DotLiquid is a great project and has been around for a lot longer than Liquid.NET and is more mature.  However, Liquid.NET is a more complete implementation of Liquid, and is built using a recursive-descent parser, so it is more flexible and extensible.  

There are several reasons that we are moving from DotLiquid to Liquid.NET, but the main reason is that Liquid is  central to our business and we wanted to ensure that we could provide a solid base to develop on.
