# Notation

`LMB`: Left mouse button

`RMB`: Right mouse button

# Importing data into pyMINFLUX

pyMINFLUX can open MINFLUX datasets exported from Abberior Imspector in
either NumPy (`*.npy`) or Matlab (`*.mat`) format. Use the `Load` button in the main window or `File > Load` to select the file to be opened.

Currently, pyMINFLUX is compatible only with the default acquisition sequences included with the MINFLUX system. The internal dataframe is built by importing the MINFLUX variables from the following iterations:

| Variable            | 2D dataset | 3D dataset |
| ------------------- | ---------- | ---------- |
| `efo`               | 4          | 9          |
| `cfr`               | 4          | 6          |
| `dcr`, `eco`, `loc` | 4          | 9          |

# pyMINFLUX main window

![1_MainWindow](https://github.com/bsse-scf/pyMINFLUX/assets/132583392/6517e3d2-476c-4c5b-a89b-d9cd58a0df88)
Image 1: pyMINFLUX main window.

## Pipeline toolbar

The left part of the pyMINFLUX main window contains links and shortcuts to all the analysis tools in the suggested workflow order (**color unmixing**, followed by **fluorophore selection** and **filtering**).

## Data Plotter

Upon loading, the Data Plotter displays the `(x, y)` positions of the localizations read from the file (a `z`-projection is displayed for 3D datasets). The size of the dots used to represent each of the localizations does not scale with the zoom factor (mouse wheel) so that localizations can be precisely observed at high resolution. The canvas can be moved by `LMB`-clicking and dragging.

The Data Plotter view can be exported as an image (`RMB > Export...`). Additionally, distances can be measured between any two points on the canvas by `Ctrl+LMB` and dragging; and localizations can be selected either individually (`LMB` on individual dots) or with a selection box (`Shift+LMB` on Linux and Windows; `CMD+LMB` on macOS).

The toolbar under the Data Plotter includes the settings for color-coding the localizations (either by trace or fluorophore ID), the option to draw only the average localization for each trace ID, and the drop-down
menus to select any MINFLUX variable (`tid`, `tim`, `x`, `y`, `z`, `efo`, `cfr`, `eco`, `dcr`, `dwell` time and the fluorophore ID `fluo`) to be plotted instead of the default `x` and `y`.

## Dataframe inspector

This panel allows for manual inspection of all MINFLUX variables for the localizations selected in the Data Plotter (either by clicking or with the selection box).

# Filtering tools

> Implementation detail: internally, localizations that are removed from the various filters are not dropped from the dataframe; instead, they are just flagged as rejected. The **Reset** button quickly reverts the dataset to its original state by reverting the flag.

## DCR unmixing

The Unmixer can be accessed through the corresponding button in the pipeline toolbar. It defaults to displaying a histogram with the distribution of `dcr` values in the dataset (the bin size is automatically calculated according to the data range, but it can also be manually adjusted in the **Histogram settings** tab).

For two-color MINFLUX datasets, localizations can be assigned to a specific fluorophore species based on its `dcr` value in two ways:

1.  **Automatic assignment**: after specifying the number of fluorophores in the drop-down menu, the **Detect** button applies a Gaussian-mixture model fitting to separate the two populations, each one highlighted with a different color in the histogram.
    
2.  **Manual assignment**: the user enters a `dcr` threshold value to split the distribution; the **Preview** button highlights the resulting populations.

Regardless of the method used, the **Assign** button assigns a specific fluorophore ID to each localization in the dataframe. The **Active color** drop-down menu in the pipeline toolbar can then be used to select the fluorophore that will be plotted in the main Plotter and that will be affected by the filtering tools. Additionally, color-coding by fluorophore ID can be used (via the drop-down menu in the Data Plotter toolbar).

## Time Inspector

The Time Inspector can be accessed through the corresponding button in the pipeline toolbar. By default, it shows the number of localizations per minute over the course of the MINFLUX measurement. Alternatively, the average localization precision per minute (optionally weighted by its standard error) can be selected from the drop-down menu.

The Time Inspector allows time-based cropping of the dataset, for instance to remove the initial minutes of the acquisition or an interval with poor sample stabilization. For this purpose, the ROI on the histogram can
be resized and dragged, and the localizations included in it can be either kept or removed by clicking the corresponding button in the toolbar at the top.

## Analyzer

The Analyzer can be accessed through the corresponding button in the pipeline toolbar, it includes the `efo` and `cfr` profile for the active fluorophore, as well as the localization precision distribution for all axis.

### EFO filtering

The `efo` distribution plot in the Analyzer allows for a quick assessment of whether the MINFLUX measurement was carried out in the single-molecule regime. By analyzing the overall profile and comparing it to the results acquired with standard samples under the same conditions, the localizations originating from multiple emitters can be filtered out. This process can be approached in two ways:

1.  **Automatic thresholding**: for this, the expected frequency of single emitters (in Hz) indicated in the corresponding field in the **EFO Thresholding** tab is used. The **Detect** button will automatically find the minimum in the histogram closest to twice the expected frequency. Please notice that the expected frequency can be set and saved in the application options.
    
2.  **Manual thresholding**: this can be done by manually indicating the values in the Pipeline Toolbar text boxes or by using the ROI in the Analyzer window (either dragging the ROI itself, or setting the ROI ranges via the `RMB` context menu).

### CFR filtering

The `cfr` distribution plot in the Analyzer allows for a quick assessment of the MINFLUX iterative process accuracy. Depending on the acquisition sequence used, `cfr` values are already being used as stop criteria during the measurement process. The threshold values used on the last iteration, however, are usually quite permissive, resulting in some low-quality localizations being included on the final dataset.
Two approaches can be used again to approach `cfr` filtering:

1.  **Automatic thresholding**: for this, the `cfr` measurements are expected to be approximately normally distributed. The (lower and/or upper) cutoff values are defined as the user-specified number of robust standard deviations (the mean absolute deviation divided by 0.67449) away from the median.
    
2.  **Manual thresholding**: this can be done by manually indicating the values in the Pipeline Toolbar text boxes or by using the ROI in the Analyzer window (either dragging the ROI itself, or setting the ROI ranges on the `RMB` context menu).

### Localization precision calculation

The bottom half of the Analyzer window shows the localization precision for the active fluorophore for all axes separately.

The localization precision is calculated as follows:

* for each axis `x`, `y`, and `z`, the standard deviation of all localizations per trace ID is calculated;
* for each axis `x`, `y`, and `z`, the histogram of those standard deviations is plotted;
* a vertical line corresponding to the median of all standard deviations for each axis is overlaid to each histogram;
* the line label reports the median value +/- robust standard deviation of the deviations.

This metric is updated in real time, reflecting the changes on the dataset upon subsequent filtering steps.

> Please note that in case of 2D acquisition, the `z` axis is ignored.

# Data export

The filtered dataset can be exported in the **NumPy** (`*.npy`) or **comma-separated value** (`*.csv`) formats with the **Export** button in the Pipeline Toolbar. Please notice that localizations that were filtered out will be physically discarded in the exported files.

# Global settings

The **Options** window allows to customize several aspects of the software:

1.  **Minimum number of trace localizations** allows to select the minimum number of localizations within a trace to be considered for plotting and precision calculation. This is applied upon loading and after each filtering step (that it, if the length of a trace falls under the threshold after any filtering step, it will be dropped).
    
2.  **Bin size** to be used for `efo` distribution plotting on the Analyzer (it defaults to 1 kHz)

3.  **Expected default frequency for single emitters** to be used for automated `efo` threshold selection.
    
4.  **Default plot range** for `efo`, `cfr` and the localization precision histograms in the Analyzer.
    
5.  Whether to **use the `eco` value as weighting factor** during the calculation of the average localization position for each trace ID.

# Known issues

-   The **Export** function takes into account the active fluorophore selection. While all options for the **Active color** drop-down will work as expected when exporting as a `.csv` file, exporting as `.npy` file **will only work if Active color is set to `All`**. This is already fixed in the master branch and will be released as a fix soon.
-   The macOS application will crash when closing the 3D plotter. We are investigating the issue. In general,  however, since packaging Python apps into macOS app bundles is a notoriously brittle process, we recommend to [install pyMINFLUX via `conda` and `pip`](https://github.com/bsse-scf/pyMINFLUX#pip).