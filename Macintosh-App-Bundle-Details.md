Starting with BlocklyPropClient v0.5.4, the application is distributed in a Macintosh Application Bundle format that follows Apple's guidelines.  This bundle is automatically created through the execution of the [BlocklyPropClient.macos.spec](https://github.com/parallaxinc/BlocklyPropClient/wiki/BlocklyPropClient.macos.spec-Creation-Details) file.

The structure is summarized as follows:
- __BlocklyPropClient.app__ _application bundle_
  - __Contents__ _subfolder_
    - Info.plist _bundle description_
    - __Frameworks__ _subfolder: empty_
    - __MacOS__ _subfolder_
      - blocklypropclient _application executable_
      - libraries _.so_
      - __include__ _subfolder symbolic link_
      - __propeller-tools__ _subfolder symbolic link_
      - __tcl__ _subfolder symbolic link_
      - __tk__ _subfolder symbolic link_
    - __Resources__ _subfolder_
      - [BlocklyPropClient.icns](https://github.com/parallaxinc/BlocklyPropClient/wiki/Macintosh-Multi-Resolution-Icon-File) _icon file_
      - __include__ _subfolder_
          - other libraries
      - __lib__ _subfolder_
        - __python2.7__ _subfolder_
          - more...
      - __propeller-tools__ _subfolder_
        - __mac__ _subfolder_
          - propeller-load _propeller loader executable_
      - __tcl__ _subfolder_
        - more files
      - __tk__ _subfolder_
        - more files