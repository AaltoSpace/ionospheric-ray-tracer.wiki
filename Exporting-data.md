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

### Output format
**.dat format**

Files which are exported in .dat format, contain a set of columns. From left to right, the columns contain the following information:

1. Ray unique ID 
2. X position of the ray, in meters
3. Y position of the ray, in meters
4. Z position of the ray, in meters
5. Plasma frequency, in rad s^-1
6. Electron number density, in particles/m^3
7. Square of the refractive index
8. Launch elevation of the ray, with respect to the terrain
9. Ray frequency
10. Signal power, in dB
11. Time of flight, in sec
12. Collision Type: indicates whether the ray is travelling through the ionosphere (1), atmosphere (3), or collided with the planetary surface (2)
13. ID of the beacon from which the ray originated
14. Launch azimuth of the ray
15. Angle of Attack. Only set when the ray collided with the planetary surface (collision type = 2). In this case, the angle measured is the elevation of the ray w.r.t. the planetary surface.