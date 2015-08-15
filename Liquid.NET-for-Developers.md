Although the Liquid.NET templating language is very close to Shopify Liquid, the Liquid.NET C# code is very different from the Shopify Ruby implementation.

The main things you will need to do in C# are to parse a template, as well as how to write a tag, block or filter.

# Types

Types in liquid are `numeric`, `boolean`, `string`, `collection`, `hash`, `date`, and the special type `range`.  Any of these can take the value "nil".  These are represented with C# classes that implement IExpressionConstant.

| liquid | C# | 
| ------------- | ------------- |
| boolean  | BooleanValue  |
| numeric  | NumericValue  |
| date  | DateValue  |
| string  | StringValue  |
| collection | ArrayValue  |
| hash | DictionaryValue  |
| range | GeneratorValue  |
| ------------- | ------------- |

Arrays and Dictionaries are heterogeneous---they can take values which are 