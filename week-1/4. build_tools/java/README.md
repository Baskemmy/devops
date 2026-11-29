# My Java Build Tools Setup

I used Homebrew on the Ubuntu VM to set up Java and the build tools for my Java projects. I started with OpenJDK 17:

```bash
brew install openjdk@17
java -version
```

The version check showed OpenJDK 17 installed. I also tried a symlink command I found for registering the JDK, but it used a macOS path (`/Library/Java/JavaVirtualMachines`), so it did not work on Ubuntu. That was a useful reminder to check that an install instruction matches the operating system I'm actually using.

![The macOS JDK symlink command failed on Ubuntu, but Java 17 was installed](../images/Screenshot%20From%202026-11-29%2010-51-01.png)

When I tried selecting the Homebrew JDK path in IntelliJ, the JDK picker said the path did not exist. I had to work out which path IntelliJ expected on Linux.

![IntelliJ did not accept the JDK path I entered](../images/Screenshot%20From%202026-11-29%2010-12-50.png)

## Maven

I tried to install Maven without letting Homebrew install another JDK:

```bash
brew install --ignore-dependencies maven
```

Homebrew warned that `--ignore-dependencies` is an unsupported developer option, but Maven still installed. When I first ran `mvn`, it complained that `JAVA_HOME` was not set correctly. I added the OpenJDK path to my `.bashrc`, loaded the file again, and checked it in Nano:

```bash
echo 'export JAVA_HOME="$(brew --prefix openjdk@17)/libexec"' >> ~/.bashrc
source ~/.bashrc
nano ~/.bashrc
```

After that, I opened my Maven project and ran:

```bash
mvn package
```

It finished with `BUILD SUCCESS`. The package step took about 1 minute and 39 seconds in the screenshot.

![My Maven project packaged successfully](../images/Screenshot%20From%202026-11-29%2011-07-36.png)

## Gradle

I installed Gradle with Homebrew too:

```bash
brew install gradle
```

Homebrew installed Gradle 9.9.3 globally. I had trouble getting the Gradle settings to show up in IntelliJ at first because I was on the Welcome screen rather than inside a project. Once I opened a project, the Gradle project settings were available. The Gradle user home shown there was `/home/bask/.gradle`; that is where Gradle keeps its downloaded files, not where the Gradle program itself is installed. The Homebrew Gradle path I found was:

```text
/home/linuxbrew/.linuxbrew/opt/gradle/libexec
```

I then ran into compatibility problems with the Gradle version used by my project. The project wrapper started with Gradle 7.0, and the globally installed Gradle 9 was not a good fit for its older build configuration. I changed `distributionUrl` in `gradle/wrapper/gradle-wrapper.properties` to use Gradle 7.6.4:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-7.6.4-bin.zip
```

Then, from the project directory, I ran the wrapper:

```bash
./gradlew build
```

It downloaded Gradle 7.6.4 and finished with `BUILD SUCCESSFUL` after about 7 minutes and 50 seconds. That was the version change that finally got this project building.

![The project built successfully with Gradle 7.6.4](../images/Screenshot%20From%202026-11-29%2012-22-35.png)