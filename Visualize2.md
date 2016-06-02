To perform many first-pass analyses, we have implemented ```root.Visualize2```. This method allows non-programmers to view some basic information about a cell without using the command line at all. 

![](https://raw.githubusercontent.com/wchapman/CMBHOME/gh-pages/images/Visualize2.png)

Setting root.cel can be achieved from the drop-down menu (A), and changing the epoch can be achieved from the appropriate button (B). The desired analyses can be chosen from the tick box menu (C). Once all of this is set, press the update button (D) to generate a figure containing the results from all of the desired analyses.

|Field                      |Description                                   |
|---------------------------|----------------------------------------------|
|Title Information          |Summary information about the cell and session|
|Rate Map                   |Displays the normalized spatial rate map
|Polar Rate Map             |Displays the head direction tuning map
|Trajectory                 |Shows position (x,y) of the rat in black, and spike locations (red dots ) |
|ISI Histogram              | Histogram of the interspike interval         |
|Spike Time AutoCorrelation |                                              |
|Head Direction             |Plots head direction over time                |
|Spike Raster               |                                              |
|Rate Map Autocorrelogram   |                                              |
|Gridness Autocorrelogram   |                                              |
|Gridness 3 Score           |                                              |
|Gridness 2 Score           |                                              |
|Speed vs Firing Frequency  |Modulation of firing rate as a function of running speed, and summary stats|
|Intrinsic Frequency        |                                              |
|Precession (grid)          |Use only when grid cell suspected             |
|Precession (place)         |Use only when place cell suspected            |
|thetaModGamma              |Theta Modulation of Gamma Power               |
|waveform                   |Plots average waveform on each tetrode        |