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

\begin{tabularx}{\textwidth}{| l | X | }    %Column: in this case 3
            \hline
            \textbf{Option} & \textbf{Explanation} \\ %Heading
            \hline
            \hline
            \texttt{-c | --config [path]} & Provide a custom application configuration file, located at \texttt{path}   \\  %Content
            \texttt{-i | --iterations [num]} & The number, \texttt{num} of consecutive times every ray should be simulated. This is used for the Monte-Carlo approach. An increase in iterations will increase the number of measurements.  \\
            \texttt{-h | --help}    & Print a help text \\  
            \texttt{-o | --output [path]} & Store the output at the location indicated by \texttt{path}. It is advised to have \texttt{path} end with \texttt{.dat}, i.e. \texttt{/path/to/data.dat}    \\
            \texttt{-p | --parallelism} & The number of threads to use for the simulation   \\
            \texttt{-v | --verbose} & Verbose, display log output \\
            \texttt{-vv} & Very verbose, display both log output and debug output \\
            \hline
            \end{tabularx}
Fr example, to run the simulator on four threads, write the output to `mydata.dat` and use the configuration for the *max* scenario, one must use the following command:

```
    ./irt -o mydata.dat -p 4 config/scenario_max.json
```

Configuration files
-------------------

The configuration of the simulation and the scenarios are stored in an application and scenario configuration file, respectively. The release download includes a folder, containing one application configuration file and scenario configuration files for several scenarios. These configurations are defined in *json* format. Some of the application configuration parameters can be overridden with the use of runtime options.

An example configuration file is given in codeblock . The parameters that define the planet, its atmosphere and its ionosphere are dictated in this configuration. Parameters are defined in key-value pairs. The key dictates the name of the parameter, i.e. “radius”. The value can be given as number, scientific notation, array or text string. The simulation assumes a certain format for each value, and therefore the format as shown in the example must be used. For example, the “radius” parameter uses an integer number value. The “surfaceNCO2” parameter uses scientific notation. Note that the latter value is stated in brackets. It is assumed that all parameter names, given in the example, are self-explanatory.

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

Executing from source
---------------------

The simulation can be executed from source. The main application file is located under `src/core/main.cpp`, as seen from the root of the source code directory structure. The `main.cpp` file is a bootstrapper for the application file in `Application.cpp`. This bootstrapper is configured in both *debug* and *release* mode. In debug mode, all the unittests are run. The simulation itself is run in release mode.