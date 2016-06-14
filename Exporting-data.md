### Export types
The raytracer supports the following export formats:
* Csv: files ending with .csv
* Matlab: files ending with .dat
* Vtk: files ending with .vtk
* Json (currently unsupported): files ending with .json

### How to set an export type
The application choses the export format based on the file extension of the given output file. An output file can be set as a command-line argument with the `-o` option, as follows:
```
-o outputdata.vtk
```
When passing the above argument to the application, a vtk file will be created which contains all the output data from the simulation. As it is a vtk file, this can be easily loaded in Vtk software like ParaView.

