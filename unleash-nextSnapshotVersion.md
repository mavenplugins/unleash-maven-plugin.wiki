# unleash:nextSnapshotVersion

### Full Name
`io.github.mavenplugins:unleash-maven-plugin:3.3.3:nextSnapshotVersion`

### Description
Print the next development version calculated for this project by `MavenVersionUtil.calculateNextSnapshotVersion(String currentVersion, VersionUpgradeStrategy)`

### Attributes
* Is able to work in batch mode.
* Available since version: `3.1.0`


Required Parameters
-------------------
None


Optional Parameters
-------------------
| Name | Type | Default Value | Description |
|------|:----:|:-------------:|-------------|
| [allowRecursiveReactorOutput](#allowrecursivereactoroutput) | `boolean` | `false` | Allow recursive reactor output. If false, this goal will output the version of the root module only. If true, the goal will output the version of any reactor module of the project. |
| [currentVersion](#currentversion) | `String` | `${project.version}` | Optional parameter to input any base version for the caclculation. |
| [forceStdout](#forcestdout) | `boolean` | `false` | This parameter gives the option to output information in cases where the output has been suppressed by using `-q` (quiet option) in Maven. |
| [ouput](#output) | `File` | | Write the output of this version in a given file, instead of writing to the console.<br>**Note**: Could be a relative path. |
| [versionUpgradeStrategy](#versionupgradestrategy) | `Enum` | `DEFAULT` | Sets the strategy for development version upgrading. |

---
### allowRecursiveReactorOutput
Allow recursive reactor output. If false, this goal will output the version of the root module only. If true, the goal will output the version of any reactor module of the project.

**Type:** `boolean`    
**Default Value:** `false`  
**User Property:** `allowRecursiveReactorOutput`  
**Valid Since:** `3.1.0`  
**Valid Until:**  

---
### currentVersion
Optional parameter to input any base version for the caclculation.

**Type:** `String`  
**Default Value:** `${project.version}`  
**User Property:** `currentVersion`  
**Valid Since:** `3.2.0`  
**Valid Until:**  

---
### forceStdout
This parameter gives the option to output information in cases where the output has been suppressed by using `-q` (quiet option) in Maven.

**Type:** `boolean`  
**Default Value:** `false`  
**User Property:** `forceStdout`  
**Valid Since:** `3.1.0`  
**Valid Until:**  

This is useful if you like to use `unleash:nextSnapshotVersion` in a script call (for example in bash) like this:

**Sample Usage:**  
```
RESULT=$(mvn -q unleash:nextSnapshotVersion -DforceStdout)
echo $RESULT
```
This will only printout the result which has been calculated to `stdout`.

---
### output
Write the output of this version in a given file, instead of writing to the console.<br>**Note**: Could be a relative path.

**Type:** `java.io.File`  
**Default Value:**  
**User Property:** `output`  
**Valid Since:** `3.1.0`  
**Valid Until:**  

---
### versionUpgradeStrategy
This parameter sets the strategy for the upgrade of the development version. This strategy can only be seen as a hint as it might be the case that the respective version part is not present or does not contain a numeric part that can be incremented. The determined part of the version is incremented by 1 if it exists and contains a numeric part. If the hint specifies a part that is not applicable for incrementation the fallback strategy `DEFAULT` is applied which increments the lowest possible (rightmost) part of the version.

**Type:** Enum `com.itemis.maven.plugins.unleash.util.VersionUpgradeStrategy`  
**Allowed values**
  * **`MAJOR`:** Increments the major part of the version which is the first one.
  * **`MINOR`:** Increments the minor part of the version which is the second one.
  * **`INCREMENTAL`:** Increments the incremental part of the version which is the third one.
  * **`BUILD`:** Increments the build part of the version which is the fourth one. - since `3.2.0`
  * **`PART_5`:** Increments the build part of the version which is the fifth one. - since `3.2.0`
  * **`PART_6`:** Increments the build part of the version which is the sixth one. - since `3.2.0`
  * **`PART_7`:** Increments the build part of the version which is the seventh one. - since `3.2.0`
  * **`PART_8`:** Increments the build part of the version which is the eighth one. - since `3.2.0`
  * **`DEFAULT`:** Increments the lowest possible part of the version which is the rightmost one.

**Default Value:** `DEFAULT`  
**User Property:** `unleash.versionUpgradeStrategy`  
**Valid Since:** `3.1.0`  
**Valid Until:**  
