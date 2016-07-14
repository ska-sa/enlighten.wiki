# Creating a new release

## Quality
In order to maintain high quality standards it is important that the releases are consistent and trustworthy. Herewith some steps and guidelines to follow when creating a new release.

## Steps

1. Open up the file 'MDR_Plugin_MBSE_Plugin_xxxx_descriptor.xml' and change the value of the `version.human` property to the appropriate version of the release. The format should be `<major-version-of-mbse-plugin>.SKA<version-of-ska>` e.g. `18.SKA5`. Ensure the file is committed and pushed to the master branch on github.

2. In Eclipse, right click on 'MBSEPlugin' project and click 'Build Project'. Ensure there are no errors.

3. In Eclipse, right click on 'buildPlugin.xml' and choose 'Run As -> Ant Build'. Ensure there are no errors.

4. In Eclipse, right click on 'buildDistribution.xml' and choose 'Run As -> Ant Build'. Ensure there are no errors.

5. Rename the newly created 'MBSEPlugin.jar' and 'MBSEPlugin.zip' files to the appropriate version using the format shown in the following example:
  ```
  MBSEPlugin.jar -> MBSEPlugin-v18SKA5.jar
  MBSEPlugin.jar -> MBSEPlugin-v18SKA5.zip 
  ```

6. On github go to the [ska-tm-mbse-plugin releases page](https://github.com/ska-sa/ska-tm-mbse-plugin/releases) and choose 'Draft a new release'.

7. Fill in the release details as follows:
  * `Tag version` should be the appropriate version e.g. `18.SKA5`
  * `Release title` should also show the appropriate version with an optional short message e.g. `18.SKA5: support multiple elements`
  * `Description` should always be completed with a detailed description of the changes the release offers compared to the previous release.

8. Attach both the renamed output files i.e. the .jar and the .zip files.

9. Choose 'Publish Release'.

## Notes

* *Always ensure the plugin has been properly tested before release.*






