## Overview
If you've written or are writing a compiler for .NET, Visual Studio will use the C# Expression Evaluator (EE) by default if no custom EE exists. This might be acceptable for your purposes. However, if the C# experience isn't what you want/need, you have the option of replacing parts or all of the C# EE with your own implementation.

Microsoft has already implemented the Concord EE interface to support .NET languages (`IDkmLanguageExpressionEvaluator`). You do have the option to replace this implementation with your own, but this approach requires an enormous amount of work and is not recommended. Instead, you can customize the existing .NET EE to understand your language. There is a [sample .NET expression evaluator](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Managed-Expression-Evaluator-Sample) you can look at in this repo.

## Workflow
Here's a diagram of the .NET Expression Evaluator:
![.NET Expression Evaluator Architecture](images/ClrEE.png)

For simplicity sake, we are not showing the Concord Dispatcher, or the various components involved in communicating between the UI and EE components.

When the user evaluates an expression in the Watch window, for example `a + 1`, the workflow is:

1. The debugger UI requests an evaluation of the expression `a + 1`. The evaluation request contains not only text, but also the target language, display radix, information about the current code location, and various other flags.
1. Through the Concord API / Dispatcher, the request gets routed to the "Managed EE" component. This is Microsoft's implementation of `IDkmLanguageExpressionEvaluator`.
1. The "Managed EE" component then calls to an *Expression Compiler* to compile the text into IL. The input of the Expression Compiler is the same as all of the information passed into "Managed EE" component.  The correct Expression Compiler is selected by the Dispatcher based on the filters in the [vsdconfig](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Component-discovery-and-configuration) files registered with Concord.
1. If no suitable Expression Compiler exists for the current language, the C# compiler will be used by default.
1. Once the "Managed EE" has the compiled expression, it sends this information to the "CLR Inspector" component.  When remote or 64-bit debugging, the "CLR Inspector" is in the msvsmon process and this will be a cross-process/machine call.
1. The "CLR Inspector" executes the compiled expression and works with the CLR debugging APIs (ICorDebug) to get the result value.
1. Once the "CLR Inspector" has finished executing the expression, it has a `DkmClrValue`. This is the raw/unformatted value from the CLR. This needs to be formatted into the language being debugged. *For example, if the language is C#, the value is a uint32 of number 12, and the display radix is 16, the string the user sees is "0x0000000C".*
1. The "Result Formatter" is selected by the Dispatcher based on the vsdconfig information in the same way that the Expression Compiler is selected.  If there is no suitable Result Formatter, C#'s formatter is used.
1. The result in then routed by the Dispatcher back through the "Managed EE" and then to the UI.

## Adding support for new languages
Generally, supporting a new language requires implementing the following interfaces (see below the table for more explanation about each interface:

| Interface | Purpose |
| --------- | ------- |
| [`IDkmClrExpressionCompiler`](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/CLR-Expression-Evaluators#idkmclrexpressioncompiler) | Components implementing this interface are used to generate executable PE blobs using the compiler for the current language. |
| [`IDkmClrFormatter`](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/CLR-Expression-Evaluators#idkmclrformatter) | Components implementing this interface are used to convert `DkmClrValues` into value and type strings appropriate for the current language. |
| [`IDkmLanguageFrameDecoder`](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/CLR-Expression-Evaluators#idkmlanguageframedecoder) | Components implementing this interface are used to format frames of the call stack into the strings that are visible for each row of the Call Stack window. |

### IDkmClrExpressionCompiler
For the purpose of discussing this interface, assume we are stopped at the "return" statement in the following C# function:
```C#
        private static int Func(int arg1)
        {
            int local1 = arg1 + 1;
            return local1;
        }
```

`IDkmClrExpressionCompiler` has 3 methods:

#### CompileExpression:
This method is used to convert a textual expression and context information into a PE blob that represents the compiled expression.  This method is called when the user evaluates from the Watch, Quick Watch, Immediate windows, hovers over values in the editor (DataTips), or sets a conditional breakpoint.

To see how this method works, say the user types "local1 + 10" into the Watch window.  Eventually the Dispatcher will call IDkmClrExpressionCompiler.CompileExpression.  The input is the expression (`DkmLanguageExpression`) and the current instruction address (`DkmClrInstructionAddress`).  There is also some context information about the evaluation (`DkmInspectionContext`).  **If CompileExpression is called to compile a breakpoint condition, this context information will be null**.  The output is an error message in case of compile error and a compiled inspection query (`DkmCompiledClrInspectionQuery`) if the compilation was successful.  One of the two output values should be set.

The inspection query contains a PE file with code like the following in it:
```
.class public QueryClass
{
   .method public hidebysig static int32 QueryMethod(int32 arg1) cil managed
   {
      .locals init ([0]int32 local1)
      ldloc.0
      ldc.i4.s 10
      add
      ret
   }
}
```

**_Note that the arguments and locals of the query method match the arguments and locals of the method "Func" we are evaluating in.  The code above loads the value of local slot 0 "local1", adds 10 to it and returns it._**


An inspection query can be created by calling `DkmCompiledClrInspectionQuery.Create`.  It takes the following parameters:

1. [Runtime Instance](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Navigating-the-Concord-API#dkmruntimeinstance): The runtime instance that owns the current code location.  This value is available from the instruction address parameter.
1. DkmCustomDataContainer: This value should be null. *This parameter exists due to a design limitation of the original DkmCompiledInspectionQuery API*
1. LanguageId: The current language ID. This value is available from the expression parameter to CompileExpression.
1. Binary: The PE file containing the compiled version of the expression. Example is above...
1. TypeName: The name of the type containing the query method ("QueryClass" in the example above).
1. Method: The name of the query method ("QueryMethod" in the example above).
1. Format Specifiers: A list of [format specifier](https://msdn.microsoft.com/en-us/library/e514eeby.aspx) strings if the parser found any.
1. Compilation Flags: A set of flags to provide the debugger some information about the expression.  The most important flags to set, when appropriate, are `DkmClrCompilationResultFlags.BoolResult` and `DkmClrCompilationResultFlags.PotentialSideEffect`.  Setting `BoolResult` allows the expression to be used for a "When True" breakpoint condition.  Setting `PotentialSideEffect` prevents the debugger from automatically evaluating an expression without user interaction.  This should be set for expressions that may modify the state of the process.
1. Result Category: This should normally be `DkmEvaluationResultCategory.Data`. This value is used by the debugger to select the icon to show for the value in the inspection windows.
1. Access: The access type of the field/property (`public`, `private`, `protected`, etc. in C#). This value is used by the debugger to select the icon modifier in some cases.
1. Storage Type: The storage type of the value ("None" or "Static" can be used in .NET). This value is used by the debugger to select the icon modifier in some cases.
1. Type Modifier Flags: Any additional type modifiers for the value ("None" or "Constant" for example). This value is used by the debugger to select the icon to show for the value in the inspection windows.
1. DkmClrCustomTypeInfo: This is an optional parameter that can be used to pass additional information about the value type to the formatter. *This is used in C# to support dynamic types. 'dynamic' is not a .NET type and the actual metadata type is System.Object. The C# Expression Compiler passes information to its Result Provider about which types are dynamic using `DkmCustomDataContainer`.*

#### CompileAssignment
#### GetClrLocalVariableQuery

### IDkmClrFormatter

#### GetValueString
#### GetTypeName
#### HasUnderlyingString
#### GetUnderlyingString

### IDkmLanguageFrameDecoder

#### GetFrameName
#### GetFrameReturnType