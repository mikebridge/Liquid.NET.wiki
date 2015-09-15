# Intro to Filters

A Liquid.NET filter looks something like this

```liquid
   {{ [filter expression] | myfilter: [list of arguments] }}
```

An expression is either a single value, or the result of piping a value through a chain of filters:

```liquid
  {{ "1,2,3," | rstrip: "," | split: "," | join: "-"}}
  --> "1-2-3"
```

In Shopify liquid, a filter has one argument, which a developer must parse herself.  However, Liquid.NET allows a developer to pass comma-separated arguments, which will be evaluated before they are passed in.  

```liquid
   {{ echo_args: 1, 3.0, "HELLO", myvar}}
```

# Input & Output

To write a filter, you need write a class that accepts three things:

1) the result of the "filter expression", which will be an `IExpressionConstant`, and is passed your `ApplyTo` method(s).
2) the "list of arguments", which is a set of `IExpressionConstant`s and is passed to a your constructor
3) an `ITemplateContext`, which holds values for the current state of the rendering, and is also passed to `ApplyTo`.

A filter takes the `ITemplateContext` and `IExpressionConstant`s and returns a `LiquidExpressionResult`.  A `LiquidExpressionResult` is a wrapper around an "Error" or "Success" value.

Lastly, you need to register the filter with the rendering engine.

# Casting

You can write a polymorphic filter by accepting an IExpressionConstant and returning an IExpression constant---this will allow you to accept any type and return any type:

```liquid
    // this parameterized type says we'll accept any kind of IExpressionConstant and return any
    // kind of IExpressionConstant 
    public class MyFilter : FilterExpression<IExpressionConstant , IExpressionConstant> 
    {
        public override LiquidExpressionResult ApplyTo(ITemplateContext ctx, StringValue str)
        {
           // handle a string value
        }
        public override LiquidExpressionResult ApplyTo(ITemplateContext ctx, NumericValue num)
        {
           // handle a numeric value
        }

        public override LiquidExpressionResult ApplyTo(ITemplateContext ctx, IExpressionConstant expr)
        {
           // handle an IExpressionConstant for which there is no override.
           return LiquidExpressionResult.Error("I don't know how to handle a value with type" + expr.LiquidTypeName);
        }
    }
```

The previous example specifies separate logic for handling `NumericValue`s and `StringValue`s, as well as a fallback method for handling all other values.

However, you could also make the `Source` and `Destination` types more specific.  When you use more types that implement IExpressionConstant, input will be cast before you receive it.  The following, for example, will convert the incoming result from the filter expression to a string before passing it to your ApplyTo function:

```liquid
    public class CountChars : FilterExpression<StringValue, NumericValue> 
    {
        public override LiquidExpressionResult ApplyTo(ITemplateContext ctx, StringValue str)
        {
            // ...
        }
    }
```

The filter arguments are cast (or not) using almost the same logic.  If you pass two integers as an argument to the following constructor, you'll receive a `StringValue` and a `NumericValue`:

```liquid
    public MyFilter(StringValue str, IExpressionConstant expr)
    {
        // when rendering the filter {{ abc | myfilter 1, 2 }}, this will receive
        // str == StringValue("1") and expr == NumericValue(2).
    }
```

The only difference is with `nil`--- if you are implementing FilterExpression, your constructor may see a `null` value in the case where an argument evaluates to `nil` or is missing.  But in an `ApplyTo()` command you will not receive a nil value

# FilterExpression vs. IFilterExpression

You can implement `IFilterExpression<in TSource, out TResult>`, or you can subclass `FilterExpression<in TSource, out TResult`.  FilterExpression gives you help with two things:

1) it implements some poor-man's pattern matching so that you can implement different logic for different types without having to do a lot of type checking.  
2) it gives you some default logic for handling nil: it returns nothing.  

This is just intended to handle Ruby-esque polymorphic logic without having to do a lot of type-checking or null handling.

## Polymorphism in FilterExpressions

If you want different logic for 

## Nil in FilterExpressions

If you're writing a filter with FilterExpression and want it to do something else when it is passed `nil`, you can override `ApplyToNil`.  See the [`default` filter implementation] (https://github.com/mikebridge/Liquid.NET/blob/master/Liquid.NET/src/Filters/DefaultFilter.cs) for an example of how this might work.



