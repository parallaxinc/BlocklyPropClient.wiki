These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/BlocklyPropClient/wiki/Developers) every time a new installation package is desired.

## Linux Building & Packaging
  * Open a terminal (command-line)
  * Navigate to the project
    * _$ cd ~/Projects/BlocklyPropClient_
  * Check out the needed branch from the _BlocklyPropClient_ repository
    * _$ git checkout {branch}_
  * Build BlocklyPropClient
    * $ pyinstaller BlocklyPropClient.linux.spec
      * This builds and stores the self-contained application fileset in the ./dist subfolder as BlocklyPropClient
      * See [BlocklyPropClient.linux.spec Details](https://github.com/parallaxinc/BlocklyPropClient/wiki/BlocklyPropClient.linux.spec-Creation-Details) for more information
