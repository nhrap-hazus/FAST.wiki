<h1>Here you can find handy tips, tricks, and solutions to some common issues that you may come across when using FAST</h1>

<h2> Receiving the error - Tool cannot be opened </h2>

Please perform the following steps:
1. Close the error window and/or the FAST Pre-processing Tool (if open)
2. Open the command prompt window by typing "cmd" after clicking the Windows Start button.
3. Type <b>conda env remove -n hazus_env<b>
4. Re-run FAST by double-clicking FAST.py. The tool will re-set its environment and will open successfully.

<h2> Receiving the error - CondaHTTPError: HTTP 000 CONNECTION FAILED for url <https://conda.anaconda.org/anaconda/linux-64/repodata.json> Elapsed: - <h2>

This usually occurs when the internet has a security layer that blocks access to the anaconda site in general. This can be resolved using the following steps.
1. Open the command prompt window by typing "cmd" after clicking the Windows Start button.
2. Type <b>conda config --set ssl_verify no </b> .This temporarily allows the connection to the anaconda site thus allowing FAST to install the libraries required for its environment.
3. Re-run FAST by double-clicking FAST.py. The tool will open after all required libraries are installed successfully.

<h2>Reading FAST results</h2>

FAST generates two .csv files for flood losses. One with the name of the input file + the name of the raster and the second one with an additional word "_sorted" appended to it. The latter one has the results sorted by flood depth in structure. This makes reading losses easier. Both files are stored in the same folder as the input file.