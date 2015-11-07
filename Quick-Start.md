# A Simple Template

Here's a simple template that renders a variable in HTML:
```liquid
<div>{{myvariable}}</div>
```
The C# code to render this template in Liquid.NET looks like this:
```C#
ITemplateContext ctx = new TemplateContext();                               // 1
ctx.DefineLocalVariable("myvariable", LiquidString.Create("Hello World!")); // 2
var template = LiquidTemplate.Create("<div>{{myvariable}}</div>");          // 3, 4
Console.WriteLine(template.Render(ctx));

==> <div>Hello World!</div>
```
Things to note here are:

1. The TemplateContext stores values that the template can render (along with other values).
2. Any values that you want to put into the TemplateContext in Liquid.NET are put into wrappers.   For example, the call to the static factory `LiquidString.Create(String value)` will create a string-wrapper of the type `LiquidString`. 
3. You can generate a template with `LiquidTemplate.Create(String template)` 
4. Values that are rendered are wrapped in double-parentheses: `{{` and `}}`.

## Render a Simple Collection with a "For" Tag
Liquid can render a "collection" of values like this:  

```liquid
<ul>
{% for myitem in mycollection %}
   <li>{{ myitem }}</li>
{% endfor %}
</ul>
```

```C#
ITemplateContext ctx = new TemplateContext();
ctx.DefineLocalVariable("mycollection", new LiquidCollection{{ 
   LiquidNumeric.Create(2),
   LiquidNumeric.Create(4),
   LiquidNumeric.Create(6)
}};
var template = LiquidTemplate.Create("<ul>{% for item in items %}<li>{{item}}</li>{% endfor %}</ul>");
Console.WriteLine(template.Render(ctx));

==> <ul><li>2</li><li>4</li><li>6</li></ul>
```

Here we used a Liquid *tag*.  A tag's opening and closing elements will be wrapped in `{%` and `%}`.  It usually wraps html in some way—in this case, it wraps the contents of a for loop.  A tag may have no closing delimiter, but when it does, it will look like `{% end____ %}`.