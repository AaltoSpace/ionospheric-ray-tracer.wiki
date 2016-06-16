Commands determine what kind of simulation will be run. Currently, the raytracer supports the following commands:
### Simulation
This command runs the normal ray tracing simulation. The simulation parameters are set in configuration files, as described in the user manual. How to run:
```
./ionosphericraytracer simulation <args> 
```
### Wavetypes
This command runs a test of the magneticfield effects on raytraces. Using this command, the refractive index is calculated for f=0 to f=30MHz in both a nonmagnetic and a magnetic ionosphere.
How to run:
```
./ionosphericraytracer wavetypes 
```
The output consists of two .dat files:
* data_IonosphereO_WaveTest.dat
* data_IonosphereX_WaveTest.dat
Both output files contain the refractive index as a function of frequency. The file `data_IonosphereO_WaveTest.dat` contains the data for the nonmagnetic case. The file `data_IonosphereX_WaveTest.dat` contains the data for the magnetic case.