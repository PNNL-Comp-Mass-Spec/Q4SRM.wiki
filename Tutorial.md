To help ensure the proper usage of Q4SRM and also give users an initial test-drive using the tool, we have created this tutorial.

* Download the current release of Q4SRM from the releases page: [GitHub Releases](https://github.com/PNNL-Comp-Mass-Spec/Q4SRM/releases/latest)
* Extract the .zip file to the desired location
* Download the tutorial file: [Tutorial.zip](Tutorial.zip)
* Extract the tutorial file to the location of the Q4SRM files

Tutorial zip file contents:
* Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a.raw
  * Thermo TSQ Vantage SRM dataset, with 161 compounds in both unlabeled and heavy-labeled versions, monitoring 3 transitions per compound, for a total of 966 monitored transitions.

## Using GUI
* Open the directory where the Q4SRM files were extracted
* Double-click `Q4SRMui.exe`
[[/images/Tutorial_Main_Blank.png|alt="Q4SRMui Data processing user interface - default"]]
* At the top right of the displayed window, click on `Browse`
* In the window that now appears, navigate to the directory where the tutorial file was extracted
[[/images/Tutorial_Select_Folder.png|alt="Q4SRMui Data processing user interface - select raw file folder"]]
* You can click `Open Folder` without selecting a file, or select `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a.raw` and click `Open`
* Now `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a` will appear after a moment in the main window under `Available Datasets`. You can select it and click the `>>` button to move it to the `Datasets to Process`, or do nothing (if there are no datasets in the `Datasets to Process` box, all datasets under `Available Datasets` will be processed)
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

After processing is complete with the above settings, you will see the files `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a_heavyPeaks.tsv`, `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a_heavyPeaks_summary.png`, `Rush2_p14RR_62_26Oct17_Smeagol-WRUSHCol3_75x20a_heavyPeaks.pdf`, and `HeavySummary.tsv` in the directory where the tutorial file was extracted.
[[/images/Tutorial_FolderContents.png|alt="Q4SRMui Data processing - Final folder contents"]]

## Using command-line
