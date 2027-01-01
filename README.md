# Eclipse RCP p2 Update Test

## About

Eclipse RCP Mail template application set up for p2 self-update, with a feature, an update site and step-by-step notes.

## Context

This repository has three Eclipse projects:

- [`test`](test): a plug-in from the RCP Mail template of the plug-in project wizard, with a product configuration.
- [`test.core`](test.core): the feature for the product. It includes the p2 user interface feature `org.eclipse.equinox.p2.user.ui` and the plug-ins that p2 needs.
- [`test.update`](test.update): an update site for the feature.

[`test/instructions.txt`](test/instructions.txt) gives the steps to set up the product for p2: a product based on features, the p2 feature and plug-ins in the feature, and the export with a metadata repository.

## Mail application

![The Mail template window](doc/eclipse-rcp-p2-update-test.png)

The application is the Mail template. It has a navigation tree with two mailboxes, a message view, a menu and a toolbar.

## Run the application on macOS

These steps use macOS on Apple silicon and the latest release of the [Eclipse platform](https://download.eclipse.org/eclipse/downloads/). Step 2 finds the latest release. Step 4 finds the Java version that this release needs.

Before you start, clone this repository. Do all the steps in the same terminal window.

1. Make an empty folder and go to it:

   ```sh
   mkdir p2-test-run
   cd p2-test-run
   ```

2. Find the name of the latest Eclipse release:

   ```sh
   ECLIPSE_BUILD=$(curl -s https://download.eclipse.org/eclipse/downloads/data.json | grep -oE 'R-[0-9.]+-[0-9]{12}' | head -1)
   ECLIPSE_VERSION=$(echo "$ECLIPSE_BUILD" | cut -d- -f2)
   echo "$ECLIPSE_BUILD"
   ```

3. Download the Eclipse platform and extract it:

   ```sh
   curl -L -O "https://download.eclipse.org/eclipse/downloads/drops4/$ECLIPSE_BUILD/eclipse-platform-$ECLIPSE_VERSION-macosx-cocoa-aarch64.tar.gz"
   tar -xzf "eclipse-platform-$ECLIPSE_VERSION-macosx-cocoa-aarch64.tar.gz"
   ```

4. Find the Java version that Eclipse needs, and find a JDK for it:

   ```sh
   ECLIPSE="$PWD/Eclipse.app/Contents/Eclipse"
   JAVA_VERSION=$(grep -o 'requiredJavaVersion=[0-9]*' "$ECLIPSE/eclipse.ini" | cut -d= -f2)
   JDK_HOME=$(/usr/libexec/java_home -v "$JAVA_VERSION+")
   JDK_VERSION=$("$JDK_HOME/bin/java" -XshowSettings:properties -version 2>&1 | awk -F' = ' '/java.specification.version/ {print $2}')
   echo "Eclipse needs Java $JAVA_VERSION. The JDK is version $JDK_VERSION: $JDK_HOME"
   ```

   The JDK version must be equal to or more than the Java version. If it is less, install a JDK of the necessary version, for example from [Amazon Corretto](https://aws.amazon.com/corretto/) or [Eclipse Temurin](https://adoptium.net/temurin/releases/). Then do this step again. If no applicable JDK is installed, `java_home` gives a different JDK and shows no error. If you extracted the JDK from a `.tar.gz` file, set `JDK_HOME` to its `Contents/Home` folder after this step.

5. Set `REPO` to the path of your clone:

   ```sh
   REPO=~/eclipse-rcp-p2-update-test
   ```
6. Compile the plug-in:

   ```sh
   PLUGIN="$REPO/test"
   ECLIPSE_JARS=$(find "$ECLIPSE/plugins" -name '*.jar' | tr '\n' ':')
   mkdir -p build/classes
   "$JDK_HOME/bin/javac" -nowarn -cp "$ECLIPSE_JARS" -d build/classes $(find "$PLUGIN/src" -name '*.java')
   ```

7. Make the plug-in jar and copy it to the `dropins` folder of Eclipse:

   ```sh
   (cd "$PLUGIN" && cp -R plugin.xml META-INF icons product_lg.gif splash.bmp "$OLDPWD/build/classes/")
   (cd build/classes && "$JDK_HOME/bin/jar" cfm ../test_1.0.0.jar META-INF/MANIFEST.MF .)
   mkdir -p "$ECLIPSE/dropins"
   cp build/test_1.0.0.jar "$ECLIPSE/dropins/"
   ```

   The files in the jar are the files that `build.properties` of the plug-in names.

8. Start the application:

   ```sh
   Eclipse.app/Contents/MacOS/eclipse -vm "$JDK_HOME/lib/libjli.dylib" -application test.application -product test.product -data "$PWD/workspace"
   ```

   Use the two options `-application` and `-product`. Without `-application`, Eclipse starts its own workbench.

9. If the window does not come to the front, click **Eclipse** in the Dock.

These steps were tested on macOS 26.7 with Eclipse 4.42 and Temurin JDK 25.0.5.

Known limitations:

- These steps run only the plug-in. They do not export the product, and they do not test a p2 update.
- The description, copyright and license in `feature.xml` are the placeholder text of the feature template.

## Credits

- The Mail application and its images are from the Eclipse RCP Mail template, under the Eclipse Public License.
