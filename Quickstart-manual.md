The simulation can be configured in two ways. First, runtime options allow to set certain parameters at the command line. Second, configuration files store the configuration of both the scenario used and the application settings.

This section assumes that you are running a linux machine. The commands will not work on Windows.

Quickstart
----------

The simulation is executed with the following command:

```
    ./irt <program> config/scenario_nominal.json
```
Two arguments are obligatory:
- the program to run: default option is `simulator`
- the configuration file for the scenario. Point to some json file.

Note that this command should be executed in the folder where the binary is downloaded. The command runs the simulation for the nominal scenario. The last parameter always indicates the configuration file for the planetary environment which should be used. In this example, the environment for the *nominal scenario* is used. Furthermore, the simulation assumes that a file exists at the relative path config/config.json. This file is automatically loaded.

The results of the simulation are stored in a data file, which can be easily loaded by Matlab or some csv reader. The default location of the data file is *Debug/data.dat*. Ensure that the *Debug* folder exists before running the simulator.

Runtime options
---------------

Several options can be passed to the simulation to alter application settings. The options can be provided in the command line as follows:

```
    ./irt [-opts] scenarioConfig
```

The options are supplied as the first arguments. The scenario configuration file is always the last argument. This configuration file is also obligatory. Table lists the options that can be supplied.

| Option               | Argument  |
|----------------------|----------------------|
|`-c / --config [path]`|Provide a custom application configuration file, located at `path`|
|`-i / --iterations [num]`|The number, `num` of consecutive times every ray should be simulated. This is used for the Monte-Carlo approach. An increase in iterations will increase the number of measurements|
|`-h / --help`|Print a help text|
|`-o / --output [path]`|Store the output at the location indicated by `path`.|
|`-p / --parallelism`|The number of threads to use for the simulation. For best results, ensure that this value equals the number of available processor cores on your system|
|`-v / --verbose`|Verbose, display log output
|`-vv`|Very verbose, display both log output and debug output|

Fr example, to run the simulator on four threads, write the output to `mydata.dat` and use the configuration for the *max* scenario, one must use the following command:

```
    ./irt -o mydata.dat -p 4 config/scenario_max.json
```

Configuration files
-------------------

The configuration of the simulation and the scenarios are stored in an application and scenario configuration file, respectively. The release download includes a folder, containing one application configuration file and scenario configuration files for several scenarios. These configurations are defined in *json* format. Some of the application configuration parameters can be overridden with the use of runtime options.

### Scenario configuration file
An example configuration file for a scenario is shown below . The parameters that define the planet, its atmosphere and its ionosphere are dictated in this configuration. Parameters are defined in key-value pairs. The key dictates the name of the parameter, i.e. “radius”. The value can be given as number, scientific notation, array or text string. The simulation assumes a certain format for each value, and therefore the format as shown in the example must be used. For example, the “radius” parameter uses an integer number value. The “surfaceNCO2” parameter uses scientific notation. Note that the latter value is stated in brackets. It is assumed that all parameter names, given in the example, are self-explanatory.

A multilayer ionosphere is defined by adding an extra block with parameters to the “layer parameter”, which itself is an array. Example contains an ionosphere with two layers: the M2 and M1 layer. Further information about the json format is found at [http://json.org](http://json.org).

```
    {
        "name": "Mars",
        "radius": 3390000,
        "surfaceNCO2": "2.8e17",
        "surfaceTemperature": 200,
        "atmosphere": {
            "start": 1000,
            "end": 40000,
        },
        "ionosphere": {
            "start": 70000,
            "step": 125,
            "end": 250000,
            "layers": [{
                "name" : "M2 Layer",
                "peakProductionAltitude": 130000,
                "electronPeakDensity": "1.8e11",
                "neutralScaleHeight": 11000,
                "type": "chapman"
            },{
                "name" : "M1 Layer",
                "peakProductionAltitude": 110000,
                "electronPeakDensity": "9.0e10",
                "neutralScaleHeight": 7600,
                "type": "chapman"
            }]
        }
    }
```

### Application configuration file
The application configuration file stores settings relevant to running the simulation, as well as global parameters. Currently, the following items can be set in the application configuration file:
* parallelism: how many threats to use for the simulator
* tracingLimit: the maximum number of tracings to perform per ray
* frequencies: the range of frequencies to simulate. This setting contains a `min`,`step`, and `max` subsetting, which dictate the minimum and maximum frequencies, as well as the step size
* SZA: Same as above, but for the solar zenith angle. This is the angle of the ray w.r.t to the Solar Zenith, i.e. pointing to the Sun. 
* Azimuth: Same as above, but for the azimuth. The azimuth is defined as 0 degrees facing westward, and 180 degrees facing eastward
* beacons: allows setting the position of the beacons, as well as the antenna type that they use
* magneticFields: allows setting the origin, direction and magnitude of a magnetic field.

The full syntax of an application configuration file is shown below:
```
{
    "parallelism": 4,
    "iterations": 1,
    "tracingLimit": 5000,
    "angularStepSize": "0.03491",
    "frequencies": {
        "min": 2500000,
        "step": 1000000,
        "max": 5500000
    },
    "SZA": {
		"min": 0.0,
		"step": 5,
		"max": 75.0
	},
	"azimuth": {
		"min": -0.0,
		"step": 0.5,
		"max": 0.0	
	},
	"beacons": [{
            "latitudeOffset": 0,
            "longitudeOffset": 0,
            "antenna": {
                "type": "IsotropicAntenna",
                "nominalSignalPower": 0
            }
        }
	],
	"magneticFields": [{
			"location": [0, 0, 0],
			"direction": [0, 0, 1],
			"type": "dipole",
			"strength": 0.00005
		}
	]
}
```

Executing from source
---------------------

The simulation can be executed from source. The main application file is located under `src/core/main.cpp`, as seen from the root of the source code directory structure. The `main.cpp` file is a bootstrapper for the application file in `Application.cpp`. This bootstrapper is configured in both *debug* and *release* mode. In debug mode, all the unittests are run. The simulation itself is run in release mode.