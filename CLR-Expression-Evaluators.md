## Overview
If you've written or are writing a compiler for .NET, Visual Studio will use the C# Expression Evaluator (EE) by default if no custom EE exists. This might be acceptable for your purposes. However, if the C# experience isn't what you want/need, you have the option of replacing parts or all of the C# EE with your own implementation.

Microsoft has already implemented the Concord EE interface to support .NET languages (`IDkmLanguageExpressionEvaluator`). You do have the option to replace this implementation with your own, but this approach requires an enormous amount of work and is not recommended. Instead, you can customize the existing .NET EE to understand your language. There is a [sample .NET expression evaluator](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Managed-Expression-Evaluator-Sample) you can look at in this repro.

## Workflow
Here's a diagram of the .NET Expression Evaluator:
![.NET Expression Evaluator Architecture](images/ClrEE.png)

For simplicity sake, we are not showing the Concord Dispatcher, or the various components involved in communicating between the UI and EE components.

When the user evaluates an expression in the Watch window, for example `a + 1`, the workflow is:

1. The debugger UI requests an evaluation of the expression `a + 1`. The evaluation request contains not only text, but also the target language, display radix, information about the current code location, and various other flags.
1. Through the Concord API / Dispatcher, the request gets routed to the "Managed EE" component. This is Microsoft's implementation of `IDkmLanguageExpressionEvaluator`.
1. The "Managed EE" component then calls to an *Expression Compiler* to compile the text into IL. The input of the Expression Compiler is the same as all of the information passed into "Managed EE" component.  The correct Expression Compiler is selected based by the Dispatcher based on the filters in the [vsdconfig](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Component-discovery-and-configuration) files registered with Concord.
1. If no suitable Expression Compiler exists for the current language, the C# compiler will be used by default.
1. Once the "Managed EE" has the compiled expression, it sends this information to the "CLR Inspector" component.  When remote or 64-bit debugging, the "CLR Inspector" is in the msvsmon process and this will be a cross-process/machine call.
1. The "CLR Inspector" executes the compiled expression and works with the CLR debugging APIs to get the result value.
1. Once the "CLR Inspector" has finish executing the expression, it has a `DkmClrValue`. This is the raw/unformatted value from the CLR. This needs to be formatted into the language being debugger. *For example, if the language is C#, the value is a uint32 of number 12, and the display radix is 16, the string the user sees is "0x0000000C".*
1. The "Result Formatter" is selected based on the vsdconfig information in the same way that the Expression Compiler is selected.  If there is no suitable Result Formatter, C#'s formatter is used.
1. The result in then routed back through the "Managed EE" and then to the UI