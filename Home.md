# FlowDroid Run Tool Guide
## Background
This tool is built as an extension of FlowDroid, a static taint analysis tool for Android applications to allow the comparison of FlowDroid analysis results when run with different configurations, as well as a simple support vector machine approach into determining a configuration to run FlowDroid on Android applications due to the performance limitations of FlowDroid.

## Dependencies
All FlowDroid components compiled in the repositories for `heros`, `jasmin`, `soot`, `soot-infoflow`, `soot-infoflow-android`. See <https://github.com/secure-software-engineering/soot-infoflow-android/wiki> for repositories and instructions to compile the appropriate Java libraries for FlowDroid.

Full list of file dependencies with targets to compile using **Apache Ant**:
* `soot-trunk.jar` project: `soot` target: `fulljar`
* `soot-infoflow.jar` project: `soot-infoflow` target: `jar`
* `soot-infoflow-android.jar` project: `soot-infoflow-android` target: `jar`
* `axml-2.0.jar` https://github.com/secure-software-engineering/soot-infoflow-android/raw/develop/lib/axml-2.0.jar
* `libsvm.jar` required for building FlowDroid Run Tool.

## Building FlowDroid Run Tool
Clone this repository: <https://github.com/yuleisui/FlowDroidRunTool>
### Compiling with Apache ant
From the repository, copy `ant.settings.template` to `ant.settings` and modify each field to reference the location of the file dependencies. Compile using the command `ant jar`, which will generate the class files for this project and package this into a Java archive (`.jar`) file.

## Using the tool
The FlowDroid Run Tool only provides a command line interface, one method to use the tool is to run the command `java`
 and specifying the `main` function class `flowdroid.runtool.Entry`. There are 3 compulsory arguments passed into the entry class respectively as, the Android application package to be analyzed, the directory containing the Android SDK platforms tool (see Android SDK manager <https://developer.android.com/studio/intro/update.html#sdk-manager>) and the command to use.

The program supports 3 commands, `compare`, `determineoption` and `run`, each with different compulsory / optional arguments.

`compare`:


`determineoption`:

`run`:
This command will run a FlowDroid analysis on an Android application (`.apk`) file. Additional arguments can be passed after this command to determine the configuration to run the analysis with.

## Example usage

_Compare_

`java -Xmx8g -cp soot-trunk.jar:soot-infoflow.jar:soot-infoflow-android.jar:axml-2.0.jar:flowdroid-run-tool.jar flowdroid.runtool.Entry APK_File.apk /home/user/AndroidSDK/platforms compare options.txt --log compare_output.txt`

_Determine Option_

`java -Xmx8g -cp soot-trunk.jar:soot-infoflow.jar:soot-infoflow-android.jar:axml-2.0.jar:flowdroid-run-tool.jar flowdroid.runtool.Entry APK_File.apk /home/user/AndroidSDK/platforms determineoption`

_Run_

`java -Xmx8g -cp soot-trunk.jar:soot-infoflow.jar:soot-infoflow-android.jar:axml-2.0.jar:flowdroid-run-tool.jar flowdroid.runtool.Entry APK_File.apk /home/user/AndroidSDK/platforms run --aliasflowins --nocallbacks`

Acknowledgements