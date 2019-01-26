This repo contains an a [sample C/C++ Custom Visualizer](https://github.com/Microsoft/ConcordExtensibilitySamples/tree/master/CppCustomVisualizer). The sample
changes how [`FILETIME`](https://docs.microsoft.com/en-us/windows/desktop/api/minwinbase/ns-minwinbase-filetime) variables are formatted so that instead
of showing up as a pair of unsigned 32-bit values they instead show up as a date and time.

Screenshot:

![Watch Window Screenshot](images/CppCustomVisualizer.PNG)

## Page is still under construction

Notes to include:
* Content from README.md
* Install the Child Process Debugger Extension to enable debugging
* Set the solution to Debug/x86, and the startup project to vsix
