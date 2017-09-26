When you are trying to understand if you are missing an interface, or why you code isn't being called, it can be very helpful to enable logging from the dispatcher. This will print out information about what Concord interfaces were invoked, and why that implementation was chosen.

To enable logging, make sure that 'Visual Studio extension development' tooling is installed in Visual Studio, and then open a command prompt and run the following:

```
cd /d "C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\VSSDK\VisualStudioIntegration\Tools\Bin"
(Or wherever VS is installed to)
 
.\SetEngineLogMode.cmd method [<path-to-vs>]
(The path to VS is not required if VS is installed to the default location)
```

To view logging you can either have a native or mixed mode debugger present and look in the Output Window, or run without a debugger and look at the %TMP%\vsdebugeng.dll.log file.

To re-disable logging, use `SetEngineLogMode.cmd default`.

Logging output looks like the following:
```
CALL: IDkmLaunchResumeProcess.LaunchProcess (ThreadId=23308 Class=BaseDMServices::CService IP=0x3148E10A Object=0x226C47E8 TickCount=320451421 ComponentId={8DAA4962-CC99-40D4-97F5-EFB6A7B7F206})
  Skipped: ScriptDM::CScriptDebugMonitor {520B05FA-C8E6-434C-8B1D-21E20AB22865} for 'EngineId' filter
  Skipped: ReflectionBDM.CReflectionBaseDebugMonitor {6D997B7B-E8AF-49EE-8C53-2A3C970B8A6A} for 'EngineId' filter
CALL: IDkmProcessLaunchEnvironmentFilter140.GetAdditionalEnvironmentVariables (ThreadId=23308 Class=CStandardCollectorBridge IP=0x2264D3CD Object=0x226C4898 TickCount=320451453 ComponentId={5EFFD3A6-3BF4-4A49-B6BE-2369DF2E4FD2})
RETURN: IDkmProcessLaunchEnvironmentFilter140.GetAdditionalEnvironmentVariables (hr = 0x0, ThreadId=23308, TickCount=320453031)
CALL: IDkmProcessLaunchEnvironmentFilter.GetAdditionalEnvironmentVariables (ThreadId=23308 Class=GpuEnvSetup.CGpuEnvSetup IP=0x53CE32BE Object=0x226C47C0 TickCount=320453062 ComponentId={C5D8535C-4DFE-42C7-A65F-301163C92A11})
RETURN: IDkmProcessLaunchEnvironmentFilter.GetAdditionalEnvironmentVariables (hr = 0x1, ThreadId=23308, TickCount=320453062)
CALL: IDkmProcessLaunchEnvironmentFilter.GetAdditionalEnvironmentVariables (ThreadId=23308 Class=ManagedDM::CCommonEntryPoint IP=0x31468E19 Object=0x226C47C0 TickCount=320453062 ComponentId={38A59583-E6B1-4EE4-A53C-133BE0F45E55})
RETURN: IDkmProcessLaunchEnvironmentFilter.GetAdditionalEnvironmentVariables (hr = 0x1, ThreadId=23308, TickCount=320453062)
CALL: IDkmProcessLaunchEnvironmentFilter.GetAdditionalEnvironmentVariables (ThreadId=23308 Class=PixCaptureEngine.CPixCaptureEngine IP=0x300D378E Object=0x226C47C0 TickCount=320453109 ComponentId={0C4D1BEA-0ABB-4F57-972B-4FE5368747C5})
RETURN: IDkmProcessLaunchEnvironmentFilter.GetAdditionalEnvironmentVariables (hr = 0x1, ThreadId=23308, TickCount=320453109)
RETURN: IDkmLaunchResumeProcess.LaunchProcess (hr = 0x0, ThreadId=23308, TickCount=320453109)
```