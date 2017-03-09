These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/BlocklyPropClient/wiki/Developers) every time a new installation package is desired.

## Macintosh Building & Packaging
  * Open a terminal (command-line)
  * Navigate to the project
    * _$ cd ~/PythonProjects/BlocklyPropClient_
  * Check out the needed branch from the _BlocklyPropClient_ repository
    * _$ git checkout {branch}_
  * Activate the _Virtual Python_ environment for BlocklyPropClient
    * _$ source VPython/bin/activate_
  * Build BlocklyPropClient
    * (VPython)$ PyInstaller BlocklyPropClient.macos.spec
      * This builds and stores the application bundle in the ./dist subfolder as BlocklyPropClient.app
        * See [Mac App Bundle Structure details](https://github.com/parallaxinc/BlocklyPropClient/wiki/Macintosh-App-Bundle-Details)
      * See [BlocklyPropClient.macos.spec Details](https://github.com/parallaxinc/BlocklyPropClient/wiki/BlocklyPropClient.macos.spec-Creation-Details) for more information
  * Sign and Package BlocklyPropClient (requires signing certificate in Mac's KeyChain)
    * Navigate to the package folder
      * cd package
    * Run the mac_sign_and_package script giving the proper version number and deploy option
      * To include the FTDI USB Drivers inside the installer:
        * _$ ./mac_app_sign_and_package.sh -a "BlocklyPropClient" -v 0.5.1 -r -f -d_
      * To exclude the FTDI USB Drivers from the installer:
        * _$ ./mac_app_sign_and_package.sh -a "BlocklyPropClient" -v 0.5.1 -d_
    * The installer package will be written to the ../dist subfolder as BlocklyPropClient-0.5.1-setup-MacOS.pkg
  * Deactivate the Virtual Environment...
      * _(VPython)$ deactivate_
        * The "(VPython)" prefix will now disappear from your command-line
