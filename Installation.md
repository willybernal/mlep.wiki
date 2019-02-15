# Download & Installation

1. Download MLE+.
  * You can download the latest version from [here!](https://github.com/willybernal/mlep/archive/master.zip) or clone this repository.

2. Extract files
  * Extract all files to a directory in your computer, for example **C:\software\mlep**.

3. Requirements. You need to install the following software before running MLE+:

  1. [EnergyPlus](https://energyplus.net/). You will need **the path to the installation directory** when installing mlep.
  2. [Java](https://www.java.com/en/download/manual.jsp). You will need **the path to the installation directory** when installing mlep.
  3. [Matlab](http://www.mathworks.com/products/matlab/).

  **Note: The examples on the current mlep distribution will only work for a specific version of EnergyPlus. However, if you create your own examples, you should be able to run all supported EnergyPlus versions.**  

4. Matlab
  * Open Matlab and change the current directory to the **C:\software\mlep\mlep** folder that has just been created.

5. Run installMlep.m
  * In Matlab, open the installation script **installMlep.m** located in **C:\software\mlep\mlep\installMlep.m** and follow the instructions included in the file.
  * According to the file instructions, add the **EnergyPlus path** (e.g. 'C:\EnergyPlusV8-3-0') and the **Java path** (e.g. 'C:\Program Files\Java\jre1.8.0_51\bin'). After the modifications running the script will add the necessary paths to the Matlab environment.

  **NOTE: Please read further installation instructions on installMlep.m**

6. Test installation
  * In Matlab, go to the **Examples/LegacyExample** folder and open **simple.slx**. You will need to change the settings (double click on the mlep function block) according to your E+ installation. 

# Supported Versions:
Theoretically, all versions of Matlab and EnergyPlus should run without problems. However, only the following versions have been tested and should be running without problems.

1. **Windows:**
  * Matlab 2012b, 2013b, 2015a.
  * EnergyPlus 8.1, 8.2, 8.3, 8.4, 8.5, 8.6.
  
2. **Mac:**
  * Matlab 2012b, 2013b, 2015a.
  * EnergyPlus 8.1, 8.2, 8.3, 8.4, 8.5, 8.6.

**Note: The current example included in this repo requires EnergyPlus 8.6. You can convert EnergyPlus files to other versions using the  [IDF Version Updater.](http://bigladdersoftware.com/epx/docs/8-5/auxiliary-programs/idf-version-updater.html)**

# Simulink Block Configuration
To run the examples you have to setup the Simulink Block Configuration with the right parameters.

Windows Configuration:

<img align="middle" src="https://github.com/willybernal/mlep/blob/dev/mlep/figs/mlep_setting_windows.png" height="400">

Mac Configuration:

<img align="middle" src="https://github.com/willybernal/mlep/blob/dev/mlep/figs/mlep_settings_mac.png" height="450">

