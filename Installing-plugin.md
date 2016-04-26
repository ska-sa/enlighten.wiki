## Download the latest release

Go to [SKA-TM MBSE-Plugin releases](https://github.com/ska-sa/ska-tm-mbse-plugin/releases/) and download the latest plugin zip file.

## Install the plugin

1. Open up Cameo Systems Modeler (currently only tested for v18)
1. Go to Help > Resource/Plugin Manager
1. Collapse the 'Plugins (no cost)' box
1. Make sure the 'MBSE Plugin' is not installed
1. Click on the 'Import' button below
1. Select the downloaded SKA 'MBSEPlugin.zip' file and install it.
1. Restart Cameo Systems Modeler

## Specify the correct XSL transform

1. Open up the Preferences of Cameo Systems Modeler (choose 'Options > Environment')
1. Select the 'MBSE' option
1. Change the 'Pdf Style sheet' to 'SKATransform.xsl'. 
  - A file-selection popup dialog will be shown to change this setting
  - Navigate to your Cameo installation directory and then to 'lib/xsl/fo/SKATransform.xsl'
  - If asked about paths just choose 'Use original'






