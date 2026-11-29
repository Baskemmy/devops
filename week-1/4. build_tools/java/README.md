brew install openjdk@17
sudo ln -sfn /usr/local/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk Did not work on linux. It is a mac command
java -version
java
echo "$(brew --prefix openjdk@17)/libexec" had to get the path to put in intellij jdk
history

Installing Maven
brew install --ignore-dependencies maven to prevent brew from installing conflicting jdk dependencies for maven we already have jdk 
Did not work, said it is depreciated

Installing Gradle
brew install gradle

"$(brew --prefix gradle)/libexec"
/home/linuxbrew/.linuxbrew/opt/gradle/libexec


That screen only shows General Settings because you opened Settings from the IntelliJ IDEA Welcome/Home screen (indicated by the window title Settings – IntelliJ IDEA Home), where project-specific Gradle distribution settings do not appear until a Gradle project is open.
(Note: Leave Gradle user home as /home/bask/.gradle—that is where Gradle stores its downloaded dependency cache, not where Gradle itself is installed.)

How to Set Your Local Gradle Path

1. Open or create a Gradle project from the IntelliJ IDEA Welcome screen first.
2. Once the project workspace loads, open File > Settings (or press Ctrl + Alt + S).
3. Go to Build, Execution, Deployment > Build Tools > Gradle.
4. Under the Gradle Projects section that now appears below General Settings, change Use Gradle from to Specified location and enter:text
   /home/linuxbrew/.linuxbrew/opt/gradle/libexec
   Use code with caution.
5. Set Gradle JVM to 17, then click Apply and OK.

I've always had issues with gradle

This NoSuchMethodError happens because you are running global Gradle 9 on a project built with older plugins that still call Configuration.getUploadTaskName(), a legacy API that was deprecated in Gradle 7 and removed in Gradle 9.

Fix 1: Use the Project's Gradle Wrapper (Recommended)

Run the wrapper included in your project instead of the global gradle command so it uses the exact Gradle version the project was configured for:
./gradlew build was what worked to use the specific version of gradle available in that project
but we had to change the gradle properties
Because settings.gradle fails to compile before Gradle runs the wrapper task, ./gradlew wrapper cannot update the version automatically. Edit gradle/wrapper/gradle-wrapper.properties directly to switch to Gradle 7.6.4, or set org.gradle.java.home to a JDK 11 path so Gradle 7.0 can run.1.Update Gradle Wrapper URL:2 min.Open gradle/wrapper/gradle-wrapper.properties and change distributionUrl to use gradle-7.6.4-bin.zip:PropertiesdistributionUrl=https\://services.gradle.org/distributions/gradle-7.6.4-bin.zip
Verification: Run grep distributionUrl gradle/wrapper/gradle-wrapper.properties and confirm gradle-7.6.4-bin.zip appears in the output.2.Run Build Again:1-4 min.Run ./gradlew build from /home/bask/java-app. (If you still have no network access to services.gradle.org, download gradle-7.6.4-bin.zip on another machine, place it in ~/.gradle/wrapper/dists/gradle-7.6.4-bin/<hash>/, and run ./gradlew build --offline.)Verification: The terminal prints BUILD SUCCESSFUL instead of Unsupported class file major version 61.

bask@ubuntu:~/java-app (master)$ ./gradlew build
Downloading https://services.gradle.org/distributions/gradle-7.6.4-bin.zip
...........10%............20%............30%...........40%............50%............60%...........70%............80%............90%............100%

Welcome to Gradle 7.6.4!

Here are the highlights of this release:
 - Added support for Java 19.
 - Introduced `--rerun` flag for individual task rerun.
 - Improved dependency block for test suites to be strongly typed.
 - Added a pluggable system for Java toolchains provisioning.

For more details see https://docs.gradle.org/7.6.4/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)

BUILD SUCCESSFUL in 7m 50s
3 actionable tasks: 3 executed