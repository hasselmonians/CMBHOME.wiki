## Installation
The entire package can be downloaded from GitHub at: https://github.com/wchapman/scaling-lana.git

Once the files have been downloaded from GitHub, you need to add the folder containing +CMBHOME to your MATLAB path. There are a couple of different methods to do this:

    1. GUI:
        1. Click
        2. df
    2. Commands:
        ```
        addpath('/path/to/local/git')
        ```


You can add this command to your startup.m file to execute each time that MATLAB starts up.

Once the package is in your path, type import CMBHOME.* to import the entire package to your workspace. You are now set up to use the toolbox. It is also safe to update the toolbox via GitHub without breaking your configurations.