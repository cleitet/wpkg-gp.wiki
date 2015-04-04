# Prerequisites #
WPKG-GP is written mainly in Python starting with version 0.6. The Python scripts are converted to windows executables with py2exe. If you intend to build for both x86 and x64, you will need a x64 buildhost, and to have the python packages for both x86 and x64 installed in parallell.

  * Python 2.7
  * Py2exe for python 2.7
  * win32python for python 2.7
  * NSIS 2.46 with logging patch
    * Install NSIS 2.46 and copy in the contents of  the logging patch available at: http://nsis.sourceforge.net/Special_Builds
  * Visual C++ Express 2010 (If building dll)
  * Windows SDK 7.1 (If building dll)

We have embedded the dll file in the SVN repository, as it is not likely to change too often, and you should be able to participate in the project without knowing C++ or having to install Visual C++ Express or Windows SDK 7.1. You should be able to understand Python though :)

## Note about 64 bit support ##
Starting with 0.9 we build all the python binaries for the x64 platform. The build scripts per default expect to find 32 bit python in `c:\python 2.7(x86)` and 64 bit python in `c:\python 2.7(x64)`. You can change the paths in make\_installer.cmd.

# Building WPKG-GP #
To build new MSI files for WPKG-GP you only need to run make\_installer.cmd. It has hard coded paths to python and NSIS, so make sure all the necessary components are installed.

The syntax is `make_installer.cmd [x86|x64|all] [clean|make_py|make_installer|all]`

# Debugging WPKG-GP #
You can run WPKG-GP python scripts without converting them to exe files to make development faster.

WpkgServer.py is the service. In order to debug it, you need to:
  * Uninstall WPKG-GP as the service names will crash
  * Run "WpkgServer.py install" to register the wpkg service
  * Run "WpkgServer.py debug" to start the service in debug mode.
  * Press ctrl+c to end the service
  * Run "WpkgServer.py remove" to unregister the service, so you can reinstall the compiled client.

WPKGExecuter.py is primarily used as a module for WpkgServer.py, but can be executed standalone for debugging without having to launch the service.

WpkgPipeClient.py is the pipe client connecting to WpkgServer. It takes the first argument and sends it to the pipe server, and prints the output it receives, removing the first 4 characters which are status message numbers. You can also run WpkgPipeClient.py -s hostname [Command](Command.md) to execute a command on a remote computer.

# WPKG-GP Pipe Server commands #
The specs for the commands the Pipe Server accepts are:
  * **Execute** - Starts wpkg.js
  * **Cancel** - Ends an ongoing execution of wpkg.js

# Debugging Tips #
  * Enable Verbose startup, logon, logoff and shutdown messages:
    * http://support.microsoft.com/kb/325376
  * Troubleshooting Group Policy application problems:
    * http://support.microsoft.com/kb/250842
  * How to enable user environment debug logging in retail builds of Windows:
    * http://support.microsoft.com/kb/221833/
    * http://technet.microsoft.com/en-us/library/cc759167%28WS.10%29.aspx
  * Understanding How to Read a Userenv Log Part 1:
    * http://blogs.technet.com/askds/archive/2008/11/11/understanding-how-to-read-a-userenv-log-part-1.aspx
  * UserEnv Debugging Line by Line
    * http://blogs.msdn.com/richpec/default.aspx
  * Fixing Group Policy problems by using log files
    * http://technet.microsoft.com/en-us/library/cc775423%28WS.10%29.aspx
  * Interpreting Userenv log files
    * http://technet.microsoft.com/en-us/library/cc786775%28WS.10%29.aspx

# Debugging GPE #
  * Windows >= Vista:
    * http://technet.microsoft.com/en-us/library/cc749336%28WS.10%29.aspx

# Group Policy Resources #
  * Technet GP Overview page
    * http://technet.microsoft.com/en-us/library/cc779838%28WS.10%29.aspx
  * Troubleshooting Group Policy Problems
    * http://technet.microsoft.com/en-us/library/cc787386%28WS.10%29.aspx
  * How Core Group Policy Works
    * http://technet.microsoft.com/en-us/library/cc784268%28WS.10%29.aspx
  * Optimizing Group Policy Performance
    * http://207.46.16.252/en-us/magazine/2008.01.gpperf.aspx
  * Performance team: The Basics of Group Policies
    * http://blogs.technet.com/askperf/archive/2007/06/05/the-basics-of-group-policies.aspx

# CSE information #
  * How Scripts Extension Works
    * http://technet.microsoft.com/en-us/library/cc736967%28WS.10%29.aspx
  * Information about default CSE's
    * http://trycatch.be/blogs/roggenk/archive/2008/06/23/understanding-group-policy-and-preferences-refresh-cycles-part-2.aspx
  * Client Side Processing
    * http://grouppolicy.editme.com/ClientSideProcessing

# Administrative Templates #
  * Administrative Template File Format
    * http://msdn.microsoft.com/en-us/library/aa372405%28VS.85%29.aspx
  * How Administrative Templates Extension Works
    * http://technet.microsoft.com/en-us/library/cc758189%28WS.10%29.aspx

# Group Policy Object Editor Resources #
  * Technet Overview page
    * http://technet.microsoft.com/en-us/library/cc737816%28WS.10%29.aspx

# CSE reference on msdn #
  * StatusMessageCallback Callback Function
    * http://msdn.microsoft.com/en-us/library/aa375087%28VS.85%29.aspx
