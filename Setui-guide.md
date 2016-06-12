This section treats how to prepare your system so that the simulation can be installed and executed. Note that all steps are necessary, even if you downloaded the binary. The simulation tool makes use of external libraries, which need to be available on your system in order for the simulation to work. At the time of writing, only Linux is supported.

The source code of the simulation is available as a GitHub repository, under the MIT license. The code can be found on:
<http://github.com/rvangijlswijk/ionospheric-ray-tracer>

Prerequisites
-------------

This project makes use of the following packages:

-   GTest: <http://code.google.com/p/googletest/>

-   Boost libraries: <http://www.boost.org/>

-   scons: <http://www.scons.org/>

-   jsoncpp: <https://github.com/open-source-parsers/jsoncpp>

GTest is included in the source, but it is required to have both the boost and scons json libraries installed locally.

Installation on Linux
---------------------

The following section treats how to prepare your system for this package if you want to compile it from source. This procedure is tested on systems running *Ubuntu 14.04* and *Ubuntu 14.10*.

#### Step 1

Install git:

\begin{code}
            \begin{lstlisting}[frame=single,style=nonumbers]
    sudo apt-get install git
            \end{lstlisting}
        \end{code}
#### Step 2

Ensure that the required build packages and libraries are installed. The minimum required gcc is gcc 4.9.

\begin{code}
            \begin{lstlisting}[frame=single,style=nonumbers]
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install build-essential g++ gcc python-dev
        autotools-dev libicu-dev build-essential libbz2-dev
        libstdc++
            \end{lstlisting}
        \end{code}
#### Step 3

Install the boost libraries. The minimum required version is libboost-1.55.

\begin{code}
            \begin{lstlisting}[frame=single,style=nonumbers]
    sudo aptitude install libboost-all-dev
            \end{lstlisting}
        \end{code}
#### Step 4

The next step is to download and compile the json library, *jsoncpp*. This library requires the software configuration tool *scons*, so that needs to be installed as well. Note that the version number of gcc might vary on your system. In the example below, gcc-4.9.2 is used:

\begin{code}
            \begin{lstlisting}[frame=single,style=nonumbers]
    sudo apt-get install scons
    git clone https://github.com/open-source-parsers/jsoncpp.git
    cd jsoncpp
    scons platform=linux-gcc
    sudo cp libs/linux-gcc-4.9.2/libjson_linux-gcc-4.9.2_libmt.so
        /usr/lib
            \end{lstlisting}
        \end{code}
#### Step 5

The final step is to download the simulator itself. The release versions of the simulator are found and tagged on this github.
One should download the file `irt.zip` in order to obtain the executable. This zipfile contains the executable, and a set of configuration files, which are required to configure the simulation. The zipfile must be unzipped to some folder on your system. Within this folder, the simulator can be executed.
