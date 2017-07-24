# Incorrect Settings
<img align="middle" src="https://github.com/willybernal/mlep/blob/dev/mlep/figs/AcceptTimeOut_Error.png" height="200">

* If you got the previous error message, your MLE+ settings (in Simulink block) ARE MOST LIKELY NOT correctly set.
* Double check your settings according to the section on Simulink Block Configuration.

Other Types of eror might be trying to run an IDF file version with the wrong E+ executable version. 
* Get further insight to the erorr by checking **mlep.log** & **eplus_name_file.err** 

<img align="middle" src="https://github.com/willybernal/mlep/blob/dev/mlep/figs/Debug_Files.png" height="400">

# Matlab Permission Limitations.

<img align="middle" src="https://github.com/willybernal/mlep/blob/master/mlep/figs/savepath_error.png" height="400">

* Matlab cannot save changes to the pathdef.m. Most likely, you do not have the permission to do this. This occurs when you run **installMlep.m**. At the end of **installMlep.m**, make the following changes:

From:
`% Save Paths
savepath`

To:
`% Save Paths
savepath('custom/path/where/to/save/your/pathdef/file')`

Make sure you have read/write access to that folder. You can get more information in [savepath](https://www.mathworks.com/help/matlab/ref/savepath.html).


