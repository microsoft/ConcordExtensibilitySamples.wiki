The basic unit of extensibility in Concord is a component. A component contains code (compiled dll) and a configuration file which describes when the code should be used. The configuration is in a _.vsdconfig_ file which is shipped with the dll. Vsdconfig files are a binary format which is created with a tool that ships in the Visual Studio SDK (vsdconfigtool.exe). Vsdconfigtool.exe takes an XML input file (.vsdconfigxml) that contains this configuration information, it validates the configuration, and then spits out the .vsdconfig file.
Concord dynamically discovers the set of components which are available when it is first initialized in the Visual Studio process. It does so by looking for .vsdconfig files. The recommended way to ship .vsdconfig files is by including it in a VSIX package. The other option is to install it into the debugger’s directory (<vsinstallroot>\Common7\Packages\Debugger). Vsdconfig files do NOT need to be installed on the remote computer – the debugger will automatically transfer them over the wire. However, implementation dlls which must be loaded on the target computer need to be installed next to msvsmon.exe (dlls aren’t automatically transferred).


Configuration files contain the following information:
* It contains a GUID to identify the component. Use a GUID generation tool (ex: Tools->Create GUID in Visual Studio) to create a new value.
* It contains the information needed to load the implementation class(es) in the component. If the class is implemented in native code, this is the name of the dll, and the CLSID value. If the class is implemented in managed code, this is the assembly and class name.
* It contains the [component level](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Component-Levels) that the component will load at.
* It contain the set of interfaces that each class implements, along with filters to indicate the scenarios where the class loads.


The [Hello World Sample](https://github.com/Microsoft/ConcordExtensibilitySamples/wiki/Hello-World-Sample) gives an example of a configuration file, which is a good place to start in better understanding things. The vsdconfigxml format also has an annotated schema file (vsdconfig.xsd) which provides additional documentation (as well as validation when editing the file).
