# Prerequisites
- Installed Java Development Kit *JDK >= 8*. Environment variable *JAVA_HOME* must point to the installed JDK base directory. Prebuilt OpenJDK binaries can be get for free e.g. on [Adoptium](https://adoptium.net).
- Installed [Maven](https://maven.apache.org/). Add the maven binary directory to the PATH variable. The shell command `mvn -v` should point out installed JDK >= 8 directory.
- An internet connection to compile GAALOP (if no internet connection can be used, you need at least an access to a maven repository which is able to load maven artefacts)
- *(optional)* Installed [Maxima](https://maxima.sourceforge.io/de/index.html).
- *(optional)* Git client to fetch sources of GAALOP. [Git for Windows](https://git-scm.com/download/win) is available for Windows. For Linux, most package managers contain a *git* installation package.

# Getting the source
Use shell command `git clone https://github.com/CallForSanity/Gaalop.git` or your git client GUI to fetch the sources. Alternatively, you can also download sources manually as archive from [GAALOP repository](https://github.com/CallForSanity/Gaalop).

# Compilation
Change to the source directory and use shell command `mvn clean package` in order to build GAALOP. After successful compilation, binary files can be found on *distribution/target/distribution-x.y.z-bin/* directory. This directory is also available as precompiled binaries on [GAALOP Website](www.gaalop.de).

Without an NVD API key, your OWASP Dependency-Check scan defaults to public rate limits, causing it to take hours or frequently time out with 503 or 403 errors. You can resolve this by getting a free key and passing it to your scanner. [[1](https://nvd.nist.gov/developers/request-an-api-key), [2](https://github.com/dependency-check/azuredevops/issues/143), [3](https://github.com/dependency-check/DependencyCheck/issues/8298), [4](https://rieckpil.de/fix-sonatype-oss-index-errors-for-owasp-maven-plugin/)]
Follow these steps to generate the key and apply it to your build tool:
1.	Request the Key: Go to the [NVD API Key Request](https://www.google.com/url?sa=i&source=web&rct=j&url=https://nvd.nist.gov/developers/request-an-api-key&ved=2ahUKEwjs392DlNmVAxVMcfEDHeXeFvAQy_kOegoIAggACAAIDhAC&opi=89978449&cd&psig=AOvVaw2FqWljqR_kQgbuMhWc5g50&ust=1784358630248000) page, enter your email, and copy the provided API key.
2.	Apply to Maven: Add the `<nvdApiKey>` tag to your `<configuration>` block in your pom.xml: 

```
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>latest</version>
    <configuration>
        <nvdApiKey>YOUR_API_KEY_HERE</nvdApiKey>
    </configuration>
</plugin>
```

# Starting GAALOP
After changing to *distribution/target/distribution-x.y.z-bin/* directory, GAALOP can be started using the files `start.bat` (Windows) or `start.sh` (Linux). Alternatively, you can use the shell command `java -jar starter-1.0.0.jar` and the graphical user interface (GUI) opens. You're now ready to use GAALOP.

# Using Maxima in GAALOP (optional)
In order to use the computer algebra system Maxima in GAALOP in order to get optimized code, click in GAALOP GUI on the "Configure" button. On the panel "Global Settings Plugin" set the *maximaCommand* value to the maxima binary and activate the *optMaxima* checkbox.
In general, if you changed anything in the Configure panel, it is recommended to restart GAALOP in order to store the new configuration immediately.