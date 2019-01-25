To build Concord extensions, the following things are needed -

1. Extensions implemented in managed code: reference assemblies
2. Extensions implemented in native code: API header files (VSDebugEng.h etc) and API import library (vsdebugeng.lib)
3. All extensions: vsdconfigtool.exe along with msbuild targets to run the tool. In Visual Studio 2019 (Dev16) this is Microsoft.VSSDK.Debugger.VSDConfigTool.targets, and previous releases used Microsoft.VSDebugger.targets and Microsoft.VSDebugger.Native.targets.

All of these things can be obtained in one of two ways --- if you install the 'Visual Studio Extensibility' option in the Visual Studio you are using to develop your extension, you can use these items from the Visual Studio install. You can also obtain all of these things from packages downloaded from [nuget.org](https://nuget.org). This second approach has the advantage of making it possible to develop and perform your official builds of your extension in the latest version of Visual Studio, while still allowing it to run in older versions of Visual Studio.

[nuget.org](https://nuget.org) has the following packages:

| Name | Description |
| --------- | ------- |
| [Microsoft.VisualStudio.Debugger.Engine](https://www.nuget.org/packages/Microsoft.VisualStudio.Debugger.Engine) | Managed reference assembly for the Concord API. |
| [Microsoft.VSSDK.Debugger.VSDebugEng](https://www.nuget.org/packages/Microsoft.VSSDK.Debugger.VSDebugEng) | Native headers and import libraries for the Concord API. |
| [Microsoft.VSSDK.Debugger.VSDConfigTool](https://www.nuget.org/packages/Microsoft.VSSDK.Debugger.VSDConfigTool) | Contains vsdconfigtool.exe -- the build tool for compiling .vsdconfigxml files along with msbuild target files for running it. |
| [Microsoft.VisualStudio.Debugger.Metadata](https://www.nuget.org/packages/Microsoft.VisualStudio.Debugger.Metadata) | Managed reference assembly needed for building 'Result Provider' managed expression evaluator components. |
