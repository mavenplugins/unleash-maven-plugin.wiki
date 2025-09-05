# unleash:releaseVersion

### Full Name
`io.github.mavenplugins:unleash-maven-plugin:3.3.2:releaseVersion`

### Description
Print the release version calculated for this project by `MavenVersionUtil.calculateReleaseVersion(String currentVersion)`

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

This is useful if you like to use `unleash:releaseVersion` in a script call (for example in bash) like this:

**Sample Usage:**  
```
RESULT=$(mvn -q unleash:releaseVersion -DforceStdout)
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
