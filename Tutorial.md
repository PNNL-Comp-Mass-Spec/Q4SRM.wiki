To help ensure the proper usage of Q4SRM and also give users an initial test-drive using the tool, we have created this tutorial. It is designed to walk you through download, install and use of the program. The tutorial describes only the most basic features; other wiki pages have more detail on various options. If you have questions, please contact us through the GitHub Issues tracker.


## Download and Install
We maintain the most current release of the Q4SRM software here on GitHub. The program is meant to be run on the Windows operating system. In this tutorial we will be getting both the software tool and also a data file for demonstration. Both of these can be found at the links below. Please do the following:
* Download the current release of Q4SRM from the releases page: [GitHub Releases](https://github.com/PNNL-Comp-Mass-Spec/Q4SRM/releases/latest)
* Extract/unzip the .zip file to the desired location
* Download the tutorial file: [Tutorial.zip](Tutorial.zip)
* Extract/unzip the tutorial file to the same location as the Q4SRM files. When you have unzipped this tutorial file, you will see an SRM data file called Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a.raw. This data was acquired on a Thermo TSQ Vantage, with 161 peptides being monitored in both unlabeled and heavy-labeled versions, 3 transitions per compound, for a total of 966 monitored transitions.

After data processing is complete following the tutorial below, you should see these files in the directory where the tutorial zip file was extracted:
* `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a_heavyPeaks.tsv`
* `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a_heavyPeaks_summary.png`
* `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a_heavyPeaks.pdf`
* `HeavySummary.tsv`

These files are also available in [Tutorial_Results.zip](Tutorial_Results.zip)

[[/images/Tutorial_FolderContents.png|alt="Q4SRMui Data processing - Final folder contents"]]

## Using the GUI

There are two ways to operate Q4SRM. Here we describe the graphical user interface (GUI) method. Use the steps below to analyze the test file with the GUI.
* Open the directory where the Q4SRM files were extracted
* Double-click `Q4SRMui.exe`
[[/images/Tutorial_Main_Blank.png|alt="Q4SRMui Data processing user interface - default"]]
* At the top right of the displayed window, click on `Browse`
* In the window that now appears, navigate to the directory where the tutorial file was extracted
[[/images/Tutorial_Select_Folder.png|alt="Q4SRMui Data processing user interface - select raw file folder"]]
* Select `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a.raw` and click `Open`
* Now `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a` will appear after a moment in the main window under `Available Datasets`. You can select it and click the `>>` button to move it to the `Datasets to Process`
* Set the threshold settings in the area below as follows:
  * `Compound: Minimum summed intensity` to `500000`
  * `Compound: Elution concurrence window` to `0.50`
  * `Transition: Minimum peak distance from edge` to `0.50`
  * `Transition: Signal/Noise heuristic threshold` to `10`
[[/images/Tutorial_Main_ReadyToRun.png|alt="Q4SRMui Data processing user interface - Ready to run"]]
* Click `Process Datasets`
[[/images/Tutorial_Main_Running.png|alt="Q4SRMui Data processing user interface - Running"]]
* When processing is complete, there will be a status message at the bottom of the window saying "Finished processing datasets." for 10 seconds, and the `Process Datasets` button will no longer be grayed out.
[[/images/Tutorial_Main_Finished.png|alt="Q4SRMui Data processing user interface - Finished"]]
* Check for the output files mentioned at the beginning of the tutorial.

## Using command-line

The second interface to the Q4SRM is through a command line. For the purpose of this tutorial, it is assumed that you know how to open a command prompt in windows and navigate to the appropriate directory containing Q4SRM. We note that for this tutorial the data file has been extracted to the same location as Q4SRM, i.e. `Q4SRMcmd.exe` and `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a.raw` are in the same directory
* Open a command prompt at the directory where the Q4SRM files were extracted
* Enter the following command:
```
Q4SRMcmd.exe -raw Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a.raw 
-t 500000 -m 0.5 -ec 0.5 -sn 10
```
* When processing is complete, the command-line prompt will appear again.
* Check for the output files mentioned at the beginning of the tutorial.

For more detailed information about the command line options, please read the wiki page for [command-line tool usage](Q4SRMcmd-usage).