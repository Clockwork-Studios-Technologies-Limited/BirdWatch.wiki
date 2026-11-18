<html>
<body>
<!--StartFragment--><h1><span>How to Run BirdWatch</span></h1><p><span>This guide explains how to configure the development environment, build BirdWatch, and install the extension into BlueJ on Windows 10/11.</span></p><h2><span>1. Install Java (JDK 27)</span></h2><ol start="1"><li><p><span>Visit the </span><a href="https://www.oracle.com/java/technologies/downloads/#jdk27-windows"><span>Oracle JDK 27 downloads page</span></a><span>.</span></p></li><li><p><span>Download the </span><strong><span>Windows x64 Installer (.exe)</span></strong><span>.</span></p></li><li><p><span>Run the installer and complete the installation.</span></p></li></ol><p><span>The default installation directory is:</span></p><pre><code><span>C:\Program Files\Java\jdk-27</span></code></pre><h3><span>Configure JAVA_HOME and PATH</span></h3><p><span>You can use either method below.</span></p><p><strong><span>Method A: Windows graphical interface</span></strong></p><ol start="1"><li><p><span>Search Windows for </span><strong><span>Edit the system environment variables</span></strong><span> and open it.</span></p></li><li><p><span>Click </span><strong><span>Environment Variables</span></strong><span>.</span></p></li><li><p><span>Under System variables, click </span><strong><span>New</span></strong><span> and enter:</span></p><p><span>Variable name:</span></p><pre><code><span>JAVA_HOME</span></code></pre><p><span>Variable value:</span></p><pre><code><span>C:\Program Files\Java\jdk-27</span></code></pre></li><li><p><span>Select the </span><code><span>Path</span></code><span> variable and click </span><strong><span>Edit</span></strong><span>.</span></p></li><li><p><span>Click </span><strong><span>New</span></strong><span> and add:</span></p><pre><code><span>%JAVA_HOME%\bin</span></code></pre></li><li><p><span>Click OK to save.</span></p></li></ol><p><strong><span>Method B: Command Prompt</span></strong></p><p><span>Open Command Prompt as Administrator and execute:</span></p><pre><code><span>setx JAVA_HOME "C:\Program Files\Java\jdk-27" /M</span></code></pre><p><span>Then add Java to PATH:</span></p><pre><code><span>setx /M PATH "%PATH%;%JAVA_HOME%\bin"</span></code></pre><p><span>Close and reopen Command Prompt afterward. The graphical method is recommended if you already have a lengthy or customized PATH.</span></p><h3><span>Verify Java</span></h3><pre><code><span>java -version
javac -version</span></code></pre><p><span>Both commands should report version 27.</span></p><h2><span>2. Install Apache Maven</span></h2><ol start="1"><li><p><span>Visit the </span><a href="https://maven.apache.org/download.cgi"><span>Apache Maven download page</span></a><span>.</span></p></li><li><p><span>Download the </span><strong><span>Binary zip archive</span></strong><span> for a Maven 3.x release.</span></p></li><li><p><span>Extract it somewhere permanent, for example:</span></p><pre><code><span>C:\Program Files\Apache\Maven\apache-maven-3.9.x</span></code></pre></li></ol><h3><span>Configure MAVEN_HOME and PATH</span></h3><p><span>Use either method.</span></p><p><strong><span>Method A: Windows graphical interface</span></strong></p><ol start="1"><li><p><span>Open </span><strong><span>Environment Variables</span></strong><span> using Windows Search.</span></p></li><li><p><span>Under System variables, click </span><strong><span>New</span></strong><span>.</span></p></li><li><p><span>Enter:</span></p><p><span>Variable name:</span></p><pre><code><span>MAVEN_HOME</span></code></pre><p><span>Variable value:</span></p><pre><code><span>C:\Program Files\Apache\Maven\apache-maven-3.9.x</span></code></pre></li><li><p><span>Select </span><code><span>Path</span></code><span>, click </span><strong><span>Edit</span></strong><span>, then </span><strong><span>New</span></strong><span>.</span></p></li><li><p><span>Add:</span></p><pre><code><span>%MAVEN_HOME%\bin</span></code></pre></li><li><p><span>Save the changes.</span></p></li></ol><p><strong><span>Method B: Command Prompt</span></strong></p><p><span>Open Command Prompt as Administrator:</span></p><pre><code><span>setx MAVEN_HOME "C:\Program Files\Apache\Maven\apache-maven-3.9.x" /M</span></code></pre><p><span>Then:</span></p><pre><code><span>setx /M PATH "%PATH%;%MAVEN_HOME%\bin"</span></code></pre><p><span>Close and reopen Command Prompt. As with Java, the graphical method is safer for existing customized PATH configurations.</span></p><h3><span>Verify Maven</span></h3><pre><code><span>mvn -version</span></code></pre><p><span>Confirm that Maven is recognized and reports Java 27.</span></p><h2><span>3. Prepare the Project</span></h2><ol start="1"><li><p><span>Clone or download the BirdWatch repository.</span></p></li><li><p><span>Open the project directory containing </span><code><span>pom.xml</span></code><span>.</span></p></li><li><p><span>Copy </span><code><span>bluej.jar</span></code><span> from your BlueJ installation into:</span></p><pre><code><span>lib/bluej.jar</span></code></pre></li></ol><p><span>The project requires this file because BlueJ is declared as a system-scoped Maven dependency and is not downloaded automatically.</span></p><p><span>The project targets Java 17 and uses JavaFX 17.0.2. JDK 27 can build it because the Maven compiler is configured with </span><code><span>release 17</span></code><span>. BlueJ must use a compatible Java runtime.</span></p><h2><span>4. Build the Project</span></h2><p><span>Open Command Prompt in the project root directory (where </span><code><span>pom.xml</span></code><span> is located).</span></p><p><span>Run:</span></p><pre><code><span>mvn -U clean package</span></code></pre><p><span>This command:</span></p><ul><li><p><code><span>-U</span></code><span>: Checks for updated snapshots and missing releases.</span></p></li><li><p><code><span>clean</span></code><span>: Removes previous build output.</span></p></li><li><p><code><span>package</span></code><span>: Compiles the project, runs tests, and creates the JAR.</span></p></li></ul><p><span>A successful build displays:</span></p><pre><code><span>[INFO] BUILD SUCCESS</span></code></pre><p><span>The finished extension is:</span></p><pre><code><span>target/birdwatch-1.0.0.jar</span></code></pre><p><span>Use this JAR, not </span><code><span>original-birdwatch-1.0.0.jar</span></code><span>.</span></p><h3><span>Optional: Run the Coverage Check</span></h3><pre><code><span>mvn clean verify</span></code></pre><p><span>Unlike </span><code><span>package</span></code><span>, </span><code><span>verify</span></code><span> also runs the JaCoCo coverage check, which requires at least 75% line coverage within the configured coverage scope.</span></p><p><span>The coverage report is generated at:</span></p><pre><code><span>target/site/jacoco/index.html</span></code></pre><h2><span>5. Install the Extension</span></h2><p><span>Copy </span><code><span>target/birdwatch-1.0.0.jar</span></code><span> into either:</span></p><p><strong><span>BlueJ installation directory:</span></strong></p><pre><code><span>&lt;BlueJ installation directory&gt;\lib\extensions2\</span></code></pre><p><strong><span>User extension directory:</span></strong></p><pre><code><span>%USERPROFILE%\.bluej\extensions2\</span></code></pre><p><span>Create the </span><code><span>extensions2</span></code><span> directory if it does not exist.</span></p><p><span>Restart BlueJ. BirdWatch should appear under:</span></p><pre><code><span>Tools &gt; Export BirdWatch Report</span></code></pre><h2><span>6. Generate Reports</span></h2><p><span>BirdWatch records telemetry while you work in BlueJ.</span></p><p><span>Reports can be generated automatically when BlueJ closes or manually through:</span></p><pre><code><span>Tools &gt; Export BirdWatch Report</span></code></pre><p><span>By default, reports are saved to:</span></p><pre><code><span>%USERPROFILE%\bluej</span></code></pre><p><span>Each export generates a JSON and PDF report.</span></p><h2><span>7. Troubleshooting</span></h2>
Problem | Solution
-- | --
java or javac not recognized | Check JAVA_HOME and Java's PATH entry.
mvn not recognized | Check MAVEN_HOME and Maven's PATH entry.
Maven uses the wrong Java version | Check mvn -version and correct JAVA_HOME/PATH.
bluej.jar missing | Copy it from your BlueJ installation into lib/.
Build fails on JavaFX | Check JavaFX compatibility with your BlueJ installation.
BirdWatch does not appear in BlueJ | Check the JAR location and restart BlueJ.

<p><span>Useful diagnostic commands:</span></p><pre><code><span>echo %JAVA_HOME%
echo %MAVEN_HOME%

java -version
javac -version
mvn -version

where java
where javac
where mvn</span></code></pre><p><strong><span>Build command:</span></strong></p><pre><code><span>mvn -U clean package</span></code></pre><!--EndFragment-->
</body>
</html># How to Run BirdWatch

This guide explains how to configure the development environment, build BirdWatch, and install the extension into BlueJ on Windows 10/11.

## 1. Install Java (JDK 27)

1. Visit the [[Oracle JDK 27 downloads page](https://www.oracle.com/java/technologies/downloads/#jdk27-windows)](https://www.oracle.com/java/technologies/downloads/#jdk27-windows).
2. Download the **Windows x64 Installer (.exe)**.
3. Run the installer and complete the installation.

The default installation directory is:

```text
C:\Program Files\Java\jdk-27
```

### Configure JAVA_HOME and PATH

You can use either method below.

**Method A: Windows graphical interface**

1. Search Windows for **Edit the system environment variables** and open it.
2. Click **Environment Variables**.
3. Under System variables, click **New** and enter:

   Variable name:
   ```text
   JAVA_HOME
   ```

   Variable value:
   ```text
   C:\Program Files\Java\jdk-27
   ```

4. Select the `Path` variable and click **Edit**.
5. Click **New** and add:

   ```text
   %JAVA_HOME%\bin
   ```

6. Click OK to save.

**Method B: Command Prompt**

Open Command Prompt as Administrator and execute:

```cmd
setx JAVA_HOME "C:\Program Files\Java\jdk-27" /M
```

Then add Java to PATH:

```cmd
setx /M PATH "%PATH%;%JAVA_HOME%\bin"
```

Close and reopen Command Prompt afterward. The graphical method is recommended if you already have a lengthy or customized PATH.

### Verify Java

```cmd
java -version
javac -version
```

Both commands should report version 27.

## 2. Install Apache Maven

1. Visit the [[Apache Maven download page](https://maven.apache.org/download.cgi)](https://maven.apache.org/download.cgi).
2. Download the **Binary zip archive** for a Maven 3.x release.
3. Extract it somewhere permanent, for example:

   ```text
   C:\Program Files\Apache\Maven\apache-maven-3.9.x
   ```

### Configure MAVEN_HOME and PATH

Use either method.

**Method A: Windows graphical interface**

1. Open **Environment Variables** using Windows Search.
2. Under System variables, click **New**.
3. Enter:

   Variable name:
   ```text
   MAVEN_HOME
   ```

   Variable value:
   ```text
   C:\Program Files\Apache\Maven\apache-maven-3.9.x
   ```

4. Select `Path`, click **Edit**, then **New**.
5. Add:

   ```text
   %MAVEN_HOME%\bin
   ```

6. Save the changes.

**Method B: Command Prompt**

Open Command Prompt as Administrator:

```cmd
setx MAVEN_HOME "C:\Program Files\Apache\Maven\apache-maven-3.9.x" /M
```

Then:

```cmd
setx /M PATH "%PATH%;%MAVEN_HOME%\bin"
```

Close and reopen Command Prompt. As with Java, the graphical method is safer for existing customized PATH configurations.

### Verify Maven

```cmd
mvn -version
```

Confirm that Maven is recognized and reports Java 27.

## 3. Prepare the Project (bluej.jar already bundled with repository)

1. Clone or download the BirdWatch repository.
2. Open the project directory containing `pom.xml`.
3. Copy `bluej.jar` from your BlueJ installation into:

   ```text
   lib/bluej.jar
   ```

The project requires this file because BlueJ is declared as a system-scoped Maven dependency and is not downloaded automatically.

The project targets Java 17 and uses JavaFX 17.0.2. JDK 27 can build it because the Maven compiler is configured with `release 17`. BlueJ must use a compatible Java runtime.

## 4. Build the Project

Open Command Prompt in the project root directory (where `pom.xml` is located).

Run:

```cmd
mvn -U clean package
```

This command:
- `-U`: Checks for updated snapshots and missing releases.
- `clean`: Removes previous build output.
- `package`: Compiles the project, runs tests, and creates the JAR.

A successful build displays:

```text
[INFO] BUILD SUCCESS
```

The finished extension is:

```text
target/birdwatch-1.0.0.jar
```

Use this JAR, not `original-birdwatch-1.0.0.jar`.

### Optional: Run the Coverage Check

```cmd
mvn clean verify
```

Unlike `package`, `verify` also runs the JaCoCo coverage check, which requires at least 75% line coverage within the configured coverage scope.

The coverage report is generated at:

```text
target/site/jacoco/index.html
```

## 5. Install the Extension

Copy `target/birdwatch-1.0.0.jar` into either:

**BlueJ installation directory:**
```text
<BlueJ installation directory>\lib\extensions2\
```

**User extension directory:**
```text
%USERPROFILE%\.bluej\extensions2\
```

Create the `extensions2` directory if it does not exist.

Restart BlueJ. BirdWatch should appear under:

```text
Tools > Export BirdWatch Report
```

## 6. Generate Reports

BirdWatch records telemetry while you work in BlueJ.

Reports can be generated automatically when BlueJ closes or manually through:

```text
Tools > Export BirdWatch Report
```

By default, reports are saved to:

```text
%USERPROFILE%\bluej
```

Each export generates a JSON and PDF report.

## 7. Troubleshooting

| Problem | Solution |
|---|---|
| `java` or `javac` not recognized | Check `JAVA_HOME` and Java's PATH entry. |
| `mvn` not recognized | Check `MAVEN_HOME` and Maven's PATH entry. |
| Maven uses the wrong Java version | Check `mvn -version` and correct `JAVA_HOME`/PATH. |
| `bluej.jar` missing | Copy it from your BlueJ installation into `lib/`. |
| Build fails on JavaFX | Check JavaFX compatibility with your BlueJ installation. |
| BirdWatch does not appear in BlueJ | Check the JAR location and restart BlueJ. |

Useful diagnostic commands:

```cmd
echo %JAVA_HOME%
echo %MAVEN_HOME%

java -version
javac -version
mvn -version

where java
where javac
where mvn
```

**Build command:**

```cmd
mvn -U clean package
```