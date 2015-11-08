0.9.4 

* :bangbang: LiquidString constructor made private, wrapped value can't be null.

0.9.3

* :bangbang: All liquid type wrappers renamed from C# to Ruby Liquid naming  
* :bangbang: `LiquidHash` and `LiquidCollection` are initialized using IEnumerable shortcut syntax.
* If `TemplateContext.Options.ErrorWhenValueMissing` is set, errors are rendered when a var is undefined.