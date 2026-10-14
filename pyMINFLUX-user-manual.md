# Notation

`LMB`: Left mouse button: `RMB`: Right mouse button

<br>
<br>

# Loading and importing data into pyMINFLUX

pyMINFLUX can import MINFLUX datasets exported from Abberior iMSPECTOR in either ZARR (exported with 2410 version or higher), NumPy (`*.npy`) or Matlab (`*.mat`) format or load datasets saved in its own `.pmx` format. The native `.pmx` format also stores information about performed analysis and settings used. 

To open a file:
* use the `Load` or `Loar Zarr` buttons in the main window (Image 2, A);
* select the `File > Load` menu;
* drag a file from the system file explorer on the **Pipeline Toolbar** (left panel of the main window).

> The `Reset` button (Image 2, B) will revert back all filtering steps to their original state.

## Importer

Once a file has been loaded, pyMINFLUX will analyse the structure of the dataset and display the following metrics on the **Importer** window (Image 1):

1. Number of iterations, in the same notation as used in the sequence file.
2. Presence of valid `cfr` values within a specific iteration.
3. Whether or not an iteration is cycled through several times within each `tid`.

The outcome will depend on the nature of the loaded dataset, and will reflect some of the characteristics of the MINFLUX sequence used for the acquisition.

<br>
<img alt="Image 1 - Importer" src="https://github.com/user-attachments/assets/e0c766d4-4513-41d7-9dbc-842bf6b6784d" />
<p align="center">
Image 1: Importer window.
</p>

<br>

Through the **Importer** window, it is also possible to select the source for the different MINFLUX parameters in two different ways:

1. The `Pick last valid iteration` option, selected by default, will gather all variables from the last available iteration. In practice, this implies that for sequences without valid `cfr` values for the last iteration (such as the default 3D localisation sequence, Image 1, central panel), pyMINFLUX will read this metric from an earlier one (iteration 6 in this example).
2. By clicking on a specific iteration in the list, all metrics will be imported from it.

In both cases, the source iteration for the `cfr` and all the other metrics is highlighted with a blue background.

> Only datasets imported through the `Pick last valid iteration` option can be saved. This ensures that `.pmx` files will always contain values read from the last available iteration. The export option however, is always available regardless of the Importer settings.

> For certain MINFLUX sequences and Importer settings, there is a possibility that `cfr` values are imported from a non-relocalised iteration. In this case, only the first localisation for a given `tid` will have a valid `cfr` value.

> If a minimum number of localisations per trace larger than 1 is defined in the **Options** panel (see Global settings section), no data will be displayed on the **Data Plotter** if a non-relocalized iteration is selected as data source.  

In addition, the **Importer** window allows to specify whether the dataset is the result of a tracking experiment (`Tracking dataset` checkbox, see **Tracking support** section) and the dwell time for the selected iteration (in ms, this is used to calculate the number of dwell cycles used for a measurement). 

<br>
<br>

# pyMINFLUX main window

<img alt="Image 2 - Main window" src="https://github.com/user-attachments/assets/0e2a28a1-d645-4881-bbaa-ea94503090c1" />
<p align="center">
Image 2: pyMINFLUX main window.
</p>

## Pipeline Toolbar

The **Pipeline Toolbar**, on the left part of the pyMINFLUX main window, contains links and shortcuts to all the analysis tools in the suggested workflow order (**Multiplexing** options, followed by **Active channel** selection and **Filtering** tools).

> The **Active channel** selector affects the following downstream analysis tools: **Unmixer**, **Time inspector**, **Analyzer**, **Histogram plotter**, **Trace stats viewer**, and **FRC Analyzer**. See below for a detailed description of their functionalities.

<br>

## Data Plotter

Upon loading, the **Data Plotter** displays the `(x, y)` positions of the localizations read from the file (a `z`-projection is displayed for 3D datasets). The size of the dots used to represent each of the localizations does not scale with the zoom factor (mouse wheel) so that localizations can be precisely observed at high resolution. The canvas can be moved by `LMB`-clicking and dragging. A **scale bar** can be found on the lower-left corner of the **Data Plotter**, its size can be customised  via `RMB > Set scale bar size`.

The **Data Plotter** view and LUT legend can be exported as images (`RMB > Export...`). Additionally, distances can be measured between any two points on the canvas (`Ctrl+LMB` and dragging on Linux and Windows; `CMD+LMB` and dragging on macOS); and localizations can be selected either individually (`LMB` on individual dots) or with a selection box (`Shift+LMB`).

Since version 0.5.0, it is possible to underlay a confocal image to the MINFLUX dataset in the **Data Plotter**. Abberior iMSPECTOR .msr files can be used as source for the images (`RMB > Add confocal image`). Once loaded, the images present within the file are listed, together with the relevant metadata for their identification (image and pixel size, as well as detectors used for the acquisition) (Image 3). Underlay can be replaced (`RMB > Replace confocal image`) or removed entirely (`RMB > Remove confocal image`).

<img alt="Image 3 - Confocal image selection" src="https://github.com/user-attachments/assets/950de2f2-dbc3-4b0b-92e8-dbf08fbbc3a9" />
<p align="center">
Image 3: Confocal image selection window.
</p>

<br>

The **toolbar** under the **Data Plotter** includes the settings for color-coding the localizations (by trace, fluorophore ID, z coordinate and time), the option to draw only the average localization for each trace ID, and the drop-down menus to select any MINFLUX variable (`tid`, `tim`, `x`, `y`, `z`, `efo`, `cfr`, `eco`, `dcr`, `dwell` time and the fluorophore ID `fluo`) to be plotted instead of the default `x` and `y`. When a confocal image has been added to the **Data Plotter**, the two checkboxes at the bottom of the toolbar can be used to toggle the visibility of each dataset.

> From version 0.7.0, the `y` axis has been flipped on the **Data Plotter** to match data orientation on iMSPECTOR.

### 3D Data Viewer

Since version 0.5.0, pyMINFLUX offers a built-in viewer for 3D data visualization. Once the 3D checkbox on the **toolbar** has been activated, a new drop-down menu with the rendering options (orthogonal or 45 degree perspective) will appear. Zoom is controlled by the mouse wheel, dataset can be rotated by `LMB`-clicking and dragging and centre of rotation can be moved by Shift+`LMB`-clicking and dragging. As for 2D datasets, the resulting image can be exported (`RMB > Export...`)

<img alt="Image 4 - 3D Viewer" src="https://github.com/user-attachments/assets/e8ba54fd-cbf2-4e16-8f88-4d57a6206471" />
<p align="center">
Image 4: Built-in 3D Viewer.
</p>

<br>

>Since version 0.7.0, the ParaView](https://www.paraview.org/) plugin has been deprecated. In order to transfer data from pyMINFLUX to ParaView for additional 3D data visualization options, such as the creation of movies, a `.csv` file can be exported from pyMINFLUX and imported into ParaView via its built-in reader.

<br>

## Dataframe Inspector

The **Dataframe Inspector** allows for manual inspection of all MINFLUX variables for the localizations selected in the Data Plotter (either by clicking or with the selection box).

<br>
<br>

# Multiplexing tools

## Combiner

The **Combiner** tool (Image 5) allows for the coregistration and concatenation of files generated, for instance, during different Exchange-PAINT imaging rounds. This tool uses the Minflux Beamline Monitoring (MBM) data during the alignment process, which requires data input in ZARR format (compatible with files generated with iMSPECTOR 2410 or higher). The dialog can be opened via the dedicated button on the **Pipeline Toolbar** (Image 2, C) or by pushing Shift while opening a file via the drag-and-drop procedure.

<img alt="Image 5 - Combiner" src="https://github.com/user-attachments/assets/7fbe6b78-0486-4ed2-9f3d-24a53a818fcc" />
<p align="center">
Image 5: Combiner dialog.
</p>

<br>

Upon opening, the **Combiner** displays the position of the MBM beads detected on the ZARR files as circles (first dataset) and squares (any subsequent dataset added)(Image 5, A). An XY representation is depicted by default (Z projection in the case of 3D datasets), this can be changed via the drop-downs by the top-left of the plot.

The right part of the dialog (Image 5, B) shows the pairs of MBM beads used for the correction, there are several options to find the correspondence between the MBM beads present on both datasets:

1. By default, pyMINFLUX will pair beads with the same reference name (R followed by a number on iMSPECTOR) if found. This can be enforced via the dedicated button under "Bead Correspondence Assignments".
2. If the beads have a different reference name (due to reference layout rescan, for instance), correspondence can be manually defined via the drop-down menus. For this, the graphical representation on the left side of the panel can be helpful.
3. A semi-automated procedure is also available, requiring the input of only one bead pair, the "Assign nearest neighbours" button will auto-assign the rest.

Regardless of the method used, once the MBM beads have been paired, the transformation matrix can be defined via the "Calculate Alignment" button (this is pre-calculated if clear pairs with the same reference name are found). This will also display the mean residual distance for all beads, as well as the value per pair on the table (with values below 5 nm highlighted in green, between 5 and 10 nm in orange and above 10 nm in red). To exclude a pair of beads from the analysis, select "None" on the corresponding drop-down menu for that pair and recalculate the alignment via the "Calculate Alignment" button.

> In order to compensate for small variations between subsequent MBM measurements, the coordinates shown and used for the alignment represent the average of the first three MBM measurements in the dataset for each bead.

> Only beads used for drift correction (with an orange indicator next to their name on iMSPECTOR upon export) can be chosen as reference for the alignment process.

Custom names can be assigned to each of the channels in the combined dataset via the section at the bottom of the **Combiner** dialog (Image 5, C). The background color for each channel matches the displayed MBM beads positions and future dataset coloring on the **Data Plotter** when color-coding by fluorophore ID is applied. 

> Custom channel names can be assigned or modified anytime under (`Analysis > Channel names`).

By clicking "OK" at the bottom-right of the **Combiner** dialog, both datasets are placed on the same reference frame based on the specified MBM beads pairs. The **Data Plotter** will display the combined result color-coded by fluorophore ID (Exchange-PAINT round, in this case). The **Active channel** drop-down menu (Image 2, E) allows to visualize and/or filter only one of the channels within the dataset. Each of the channels can be subjected to further unmixing options if, for instance, two imagers coupled to spectrally distinguishable fluorophores were used on one of the rounds (see below).

> The transformation matrix used for the alignment is specified on the console under (`View > Console`).

> If more than three bead pairs are defined, the second dataset is both translated and rotated relative to the first one. When less than three are available, only translation is applied.

> Datasets processed via the combiner (except the original one, used as alignment reference) have their `tid` values modified to avoid potential conflicts caused by traces from different files having the same `tid`. The final value will be the one originally generated by iMSPECTOR plus `tid_max + 1`, where `tid_max`represents the currently highest `tid` present on the dataset.

<br>

## Unmixer

The **Unmixer** can be accessed through the corresponding button in the pipeline toolbar (Image 2, D) or from the `Analysis` menu, and allows to split a dataset (or channel within a dataset) based on different metrics.

### DCR unmixing

The dialog starts by displaying a histogram with the distribution of `dcr` values in the dataset (the bin size is automatically calculated according to the data range, but it can also be manually adjusted in the **Histogram settings** tab).

<img alt="Image 6 - Unmixer" src="https://github.com/user-attachments/assets/0bce35c0-911e-459f-85b8-9382f8f6f6e8" />
<p align="center">
Image 6: Unmixer window: DCR unmixing.
</p>

<br>

For ratiometric two-color MINFLUX acquisitions, localizations can be assigned to a specific fluorophore species based on its `dcr` value in two ways:

1.  **Automatic assignment**: after specifying the number of fluorophores in the drop-down menu, the **Detect** button applies a Gaussian-mixture model fitting to separate the two populations, each one highlighted with a different color in the histogram.

<img alt="Image 7 - Unmixer inset Auto" src="https://github.com/user-attachments/assets/a7bcdadd-b426-4862-a33f-97f40905b687" />
<p align="center">
Image 7: Automatic DCR unmixing toolbar.
</p>

<br>

2.  **Manual assignment**: the user enters a `dcr` threshold value to split the distribution; the **Preview** button highlights the resulting populations.

<img alt="Image 8 - Unmixer inset Manual" src="https://github.com/user-attachments/assets/6e4a17f2-fe52-41a5-99db-e50493e6b446" />
<p align="center">
Image 8: Manual DCR unmixing toolbar.
</p>

<br>

Once two species are found, the bottom of the **DCR unmixing** window will show the same custom channel naming options as the **Combiner** dialog.

Please notice that after assignment, a post-processing step based on simple **majority vote** will make sure that all localization within individual traces have the same fluorophore ID. It can indeed happen that within a trace, a small number of localization with extreme `dcr` values are mis-labelled by either the automatic or the manual assignment, and this step can quickly take care of it.

Regardless of the method used for classification, the **Assign** button assigns a specific fluorophore ID to each localization in the dataframe. The **Active channel** drop-down menu in the pipeline toolbar (Image 2, E) can then be used to select the channel to be plotted in the main Plotter and that affected by the filtering tools. Additionally, color-coding by fluorophore ID can be used (via the drop-down menu in the Data Plotter toolbar).

> For specially challenging datasets, it is possible to use the spectral information from all relocalised iterations in the unmixing process. By activating the **Pool DCR values (ECO-weighted)** checkbox on the **Importer** window (Image 1), `dcr` is not directly read from the selected iteration, but calculated as the weighted average (by `eco`, thus photons) of all relocalised iterations in the sequence. This way, fluctuations in the `dcr` value are averaged out, resulting in better separated peaks in the **Unmixer**.

### Time splitting

The **Time splitting** dialog allows to crop an acquisition into different channels based on time. This tool can be used, for instance, to process Exchange-PAINT measurements on which the recording process was not interrupted between imaging cycles.

<img alt="Image 9 - Unmixer, time splitting" src="https://github.com/user-attachments/assets/9b8f943e-6123-41f0-afa8-804b9cf5a831" />
<p align="center">
Image 9: Unmixer window: Time splitting.
</p>

<br>

First, the number of imaging cycles is specified on the **Number of splits** field and applied via the **Show** button. A number of sliding ROIs equal to the specified splits is then displayed over the histogram (depicting the localization ratio over time in localizations per minute). The limits of the ROIs can be defined manually or by setting the boundaries (in minutes) via (`RMB > Set boundaries...`). Similar custom channel naming options as those on the **Combiner** and **DCR unmixing** dialogs are displayed at the bottom of the dialog.

By clicking the **Assign** button, the dataset (or channel) is divided based on the defined time windows, any data point outside of them (like, for instance, the periods corresponding to washing phases on an Exchange-PAINT experiment) is discarded.

> Regardless of the criteria used during the unmixing process, any new channel generated will be assigned a new color (same as the custom name field background) and added to the bottom of the **Active channel** list.

<br>
<br>

# Filtering tools

## Time Inspector

The **Time Inspector** can be accessed through the corresponding button in the pipeline toolbar (Image 2, F). By default, it shows the number of localizations per minute over the course of the MINFLUX measurement. Alternatively, the average localization precision per minute (optionally weighted by its standard error) can be selected from the drop-down menu (Image 10, A).

<img alt="Image 10 - Time inspector" src="https://github.com/user-attachments/assets/6b1b73bb-1517-41b5-a7bb-4433f84895ad" />
<p align="center">
Image 10: Time Inspector window.
</p>

<br>

The Time Inspector allows time-based cropping of the dataset, for instance to remove the initial minutes of the acquisition or an interval with poor sample stabilization. For this purpose, the ROI on the histogram can either be resized and dragged or specified via `RMB > Set range`. The localizations included in it can be either kept or removed by clicking the corresponding button in the toolbar at the top (Image 10, B and C respectively).

> Unlike the **Time splitting** option, that divides a dataset into multiple channels, the **Time inspector** will discard or keep data based on acquisition time generating only one channel.

<br>

## Analyzer

The **Analyzer** can be accessed through the corresponding button in the pipeline toolbar (Image 2, G), it includes the `efo` and `cfr` profile for the active fluorophore (Image 11, A and B respectively), its trace length distribution (Image 11, C), as well as the localization precision distribution for all axis (Image 11, D).

<img alt="Image 11 - Analyzer" src="https://github.com/user-attachments/assets/a07eb4f9-f758-4f9c-aaaf-b87d878ffe23" />
<p align="center">
Image 11: Analyzer window.
</p>

<br>

### Trace length filtering

The Trace Length distribution in the **Analyzer** allows for quick assessment of the number of localizations achieved during an emission event (within the same `tid`). This metric will depend on the MINFLUX sequence used and the photon budget of the observed fluorophore. External contributions, such as autofluorescent compounds present in the sample, can generate extremely long traces, specially at the beginning of an acquisition.
Two approaches can be used again to approach trace length filtering:

1. **Percentile-based thresholding**: for this, the top percentile cutoff value is specified by the user.

<img alt="Image 12 - Analyzer inset length" src="https://github.com/user-attachments/assets/fb506ac8-61fe-4bbe-83ec-771ecc8a35bf" />
<p align="center">
Image 12: Trace length thresholding toolbar.
</p>

2. **Manual thresholding**: this can be done by using the ROI in the **Analyzer** window (either dragging the ROI itself, or setting the ROI ranges on the `RMB` context menu).

> The solid vertical line in the plot indicates the median value, with the dashed ones corresponding to the interquartile ranges.
> From version 0.7.0, **Trace length filtering** is shown first on the **Analyzer** to highlight the best practice in filtering order (from left to right).

### EFO filtering

The `efo` distribution plot in the Analyzer allows for a quick assessment of whether the MINFLUX measurement was carried out in the single-molecule regime. By analyzing the overall profile and comparing it to the results acquired with standard samples under the same conditions, the localizations originating from multiple emitters can be filtered out. This process can be approached in two ways:

1.  **Automatic thresholding**: for this, the expected frequency of single emitters (in Hz) indicated in the corresponding field in the **EFO Thresholding** tab is used. The **Detect** button will automatically find the minimum in the histogram closest to twice the expected frequency. Please notice that the expected frequency can be set and saved in the application options.

<img alt="Image 13 - Analizer inset efo" src="https://github.com/user-attachments/assets/3329cd9d-a7a4-4b65-8ce2-0c5b0b4c788f" />
<p align="center">
Image 13: Efo automatic thresholding toolbar.
</p>

2.  **Manual thresholding**: this can be done by manually indicating the values in the **Pipeline Toolbar** text boxes or by using the ROI in the **Analyzer** window (either dragging the ROI itself, or setting the ROI ranges via the `RMB` context menu).

### CFR filtering

The `cfr` distribution plot in the **Analyzer** allows for a quick assessment of the MINFLUX iterative process accuracy. Depending on the acquisition sequence used, `cfr` values are already being used as stop criteria during the measurement process. The threshold values used on the last iteration, however, are usually quite permissive, resulting in some low-quality localizations being included on the final dataset.
Two approaches can be used again to approach `cfr` filtering:

1.  **Automatic thresholding**: for this, the `cfr` measurements are expected to be approximately normally distributed. The (lower and/or upper) cutoff values are defined as the user-specified number of robust standard deviations (the mean absolute deviation divided by 0.67449) away from the median.

<img alt="Image 14 - Analyzer inset cfr" src="https://github.com/user-attachments/assets/523c1542-9030-4526-a563-d3a3111ca51a" />
<p align="center">
Image 14: Cfr automatic thresholding toolbar.
</p>

2.  **Manual thresholding**: this can be done by manually indicating the values in the **Pipeline Toolbar** text boxes or by using the ROI in the **Analyzer** window (either dragging the ROI itself, or setting the ROI ranges on the `RMB` context menu).


### Localization precision calculation

The bottom half of the Analyzer window shows the localization precision for the active fluorophore for all axes separately.

The localization precision is calculated as follows:

* for each axis `x`, `y`, and `z`, the standard deviation of all localizations per trace ID is calculated;
* for each axis `x`, `y`, and `z`, the histogram of those standard deviations is plotted;
* a vertical line corresponding to the median of all standard deviations for each axis is overlaid to each histogram;
* the line label reports the median value +/- robust standard deviation of the deviations.

This metric is updated in real time, reflecting the changes on the dataset upon subsequent filtering steps.

> Please note that in case of 2D acquisition, the `z` axis is ignored.

> The solid vertical line in the plot indicates the median value, with the dashed ones corresponding to the interquartile ranges.

<br>
<br>

# Other analysis tools

## Histogram Plotter

Although the **Data Plotter** can represent any MINFLUX variable as a scatter plot (via its **toolbar**), some variables are easier to interpret when displayed as a histogram (such as `efo`, `cfr` and trace length in the **Analyzer**). The **Histogram Plotter** (`Analysis > Histogram Plotter`) makes possible the representation of additional variables (`eco`, `dwell` and `tim_tot`) in histogram format outside the **Analyzer**.

<img alt="Image 15 - Histogram plotter" src="https://github.com/user-attachments/assets/0b9454de-e7e9-4bdc-b057-16dc0b786bd6" />
<p align="center">
Image 15: Histogram Plotter.
</p>

<br>

## Trace stats viewer

Several statistics are reported per trace (`Analysis > Trace Stats Viewer`). They can be visualized in the **Trace Stats Viewer** and exported to `.csv` file from the `File > Export trace stats` menu. The reported/calculated values are:

`tid`: trace ID.

`n`: number of localizations in this trace.

`mx`, `my`, `mz`: average `x`, `y` and `z` localization coordinates of the trace.

`sx`, `sy`, `sz`: localization precision as the standard deviation of the `x`, `y`, and `z` coordinates (normalized by `n` - 1).

`sxy`: combined, lateral localization precision, calculated as $\sqrt{\textrm{sx}^{2} + \textrm{sy}^{2}}$.

`exy`: standard error of the lateral localization precision, calculated as $\frac{\textrm{sxy}}{\sqrt{n}}$.

`rms_xy`: lateral root-mean square of the localization precision, calculated as $\sqrt{\frac{\textrm{sx}^{2} + \textrm{sy}^{2}}{2}}$.

`ez`: standard error of the vertical localization precision, calculated as $\frac{\textrm{sz}}{\sqrt{n}}$.

`fluo`: fluorophore ID associated to the trace.

`tim_tot`: total duration of the trace (in ms).

`avg_speed`: displacement speed of the localisations averaged over the entire `tid`.

`total_dist`: total distance covered by a given `tid`.

<img alt="Image 16 - Trace stats viewer" src="https://github.com/user-attachments/assets/a71856e2-10f3-4187-96f0-c4e3951eaeee" />
<p align="center">
Image 16: Trace Stats Viewer.
</p>

<br>

## Fourier Ring Correlation analysis

pyMINFLUX implements **Fourier Ring Correlation analysis** (`Analysis > FRC Analyzer`) (as described in Ostersehlt, L.M., Jans, D.C., Wittek, A. et al. DNA-PAINT MINFLUX nanoscopy. Nat Methods 19, 1072-1075 (2022). https://doi.org/10.1038/s41592-022-01577-1) in the **FRC Analyzer**. You can start the **FRC Analyzer** from the `Analysis` menu.

The FCR Analyzer allows to study the evolution of the signal resolution over time, and gives an idea of when it makes sense to stop acquiring new data.

The parameters are:
* **Spatial (xy) resolution (nm)**: the pixel size of the images to be correlated. Each localization is randomly assigned to one of two synthetic images with a 50% probability and binned into virtual pixels of the specified size (default is 4 nm). The created images are then correlated in Fourier space and the concentric frequency distribution is analyzed to extract the (average) resolution of the signal.
* **Endpoint estimation**: check to calculate the resolution of the entire dataset. Otherwise, a temporal analysis is performed.
* **Temporal resolution (s)**: temporal bin size to consider. The entire acquisition is broken down into bins of the specified duration, and the resolution is estimated for the cumulative distribution of the time intervals ([0; $t_1$], [0; $t_2$], ..., [0, $t_N$]): this allows to estimate the evolution of the signal resolution over time. In many cases, the resolution is expected to reach a plateau after a while. The calculation for [0; $t_N$] corresponds to the endpoint estimation. Notice that the values will slightly change with every run because of the random assignment of localizations to the two images.
* **Number of repeats**: number of repetitions of the FRC calculation for each of the bins [0; $t_i$].

The plot shows the mean resolution +/- standard error for each of the bins.

<br>
<br>

# Tracking support

Starting with Version 0.4.0, pyMINFLUX offers initial support for single-molecule tracking experiments. Once a tracking dataset is identified as such through the checkbox on the **Importer**, the following changes apply:

1. Subsequent localisations within a trace (same `tid`) will be connected by a line on the **Data Plotter**.
2. Localisation precision histograms on the **Analyzer** are substituted by the following tracking-specific metrics:
* Time resolution
* Average speed per trace
* Total distance covered per trace

<br>
<br>

# Saving and exporting data

Data and associated settings can be saved to the native pyMINFLUX `.pmx` file format. Alternatively, the filtered dataset can be exported as a **comma-separated value** (`*.csv`) format with the **Export** button in the **Pipeline Toolbar** of the `File > Export data` menu. Please notice that localizations that were filtered out will be physically discarded in the saved and exported files.

> Only datasets imported through the Pick last valid iteration option in the **Importer** can be saved. This ensures that `.pmx` files will always contain values read from the last available iteration. The export option however, is always available regardless of the Importer settings.
> For multi-channel datasets, the **Active channel** setting will be ignored, thus saving/exporting all channels within the dataset.

In addition, `File > Export trace stats` exports a series of additional, per-trace measurements and statistics (the same values that can be visualized in the **Trace Stats Viewer**).

<br>
<br>

# Plot export

All plots can be exported as high-resolution `.png` files via the `Export plot` entry in the `RMB` context menu. The resolution (DPI) of the figure can be set in the **Global settings** (see below).

<br>
<br>

# Global settings

The **Options** window allows to customize several aspects of the software:

1.  **Minimum number of trace localizations** allows to select the minimum number of localizations within a trace to be considered for plotting and precision calculation. This is applied upon loading and after each filtering step (that it, if the length of a trace falls under the threshold after any filtering step, it will be dropped).

2.  **z scaling factor** to compensate for the refractive index mismatch between the coverglass and the sample.

> By default, pyMINFLUX applies a **z scaling factor** of 0.7, as calculated by [Gwosch et al. (2020)](https://www.nature.com/articles/s41592-019-0688-0) .
  
3.  **EFO bin size (Hz)** to be used for `efo` distribution plotting on the Analyzer (it defaults to 1 kHz)

4.  **EFO expected frequency for single emitters (Hz)** to be used for automated `efo` threshold selection.
  
5.  **EFO/CFR default plot range** for `efo`, `cfr` and **Localization precision default plot range** for the histograms in the Analyzer.
  
6.  Whether to **use relative `eco` count as weighting factor** during the calculation of the average localization position for each trace ID.

7.  **Resolution** (in dots per inch) for the all plots when exported as .png images.

8. Whether to **show the console at application start**.

All options are accompanied by a `?` button for quick help.

Settings can be **set as the new default values** that will be **applied to each new `.npy` or `.mat` file when imported!** `.pmx` file will use the settings that are stored in the `.pmx` file itself.

<br>
<br>