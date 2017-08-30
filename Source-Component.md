### Source Component
> <img src="https://github.com/aminosoftware/lysine/raw/master/SourceOutputs.png" width="450">
The Source Component is the starting point in your SSIS package.  You will need to specify a Connection Manager that you have previously added that contains a layout definition and source file.  Then you can use the 'Refresh' button to generate the outputs which will then be mapped in your package using the line connections like other SSIS components.



***
Two advanced properties are provided via the properties editor which allow you to turn on detailed logging (possible performance hit) and override the filename using a variable at runtime.