As pointed out in [multiple](https://blog.jdriven.com/2017/11/modular-java-9-runtime-docker-alpine/) [blog posts](https://blog.dekstroza.io/building-minimal-docker-containers-with-java-9/), Java 9 modular runtime images created via jlink are a great way for distributing Java apps in Docker containers.
Instead of shipping a full JRE, such modular runtime image will just contain the JVM modules your app actually needs, resulting in smaller images.

But in a way, such modular runtime images are like a fat JARs, they can become rather big themselves, resulting in longer times to build and distribute them. Therefore _dependency images_ take the idea one step further and split things up into two separate Docker images:

* A Docker base image which contains a modular runtime image _only_ comprising of your application's dependencies (JVM modules and 3rd party)
* A Docker image with the actual application, which is derived from the base image and _only_ contains your application module(s)

As the dependencies of your application are going to change much less frequently than your application code itself, the base image needs to be rebuilt only rarely. Whereas the application image will be rebuilt whenever you apply changes to your app. But as this image is rather small (all the dependencies are in the base image), it is very quick to built and distribute e.g. in a Kubernetes cluster.

## Example: A dependency image for Vert.x

As an example for creating a dependency image for [Vert.x](http://vertx.io/) and how the ModiTect Maven plug-in can help you with that. You can find the complete example in the [integration tests](https://github.com/moditect/moditect/blob/master/integrationtest/vert.x/).

Let's begin by defining a Maven profile for creating the base image:

```xml
<profile>
    <id>docker-base</id>
    <build>
        <plugins>
            <plugin>
                <groupId>org.moditect</groupId>
                <artifactId>moditect-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <id>create-dependency-image</id>
                        <phase>package</phase>
                        <goals>
                            <goal>create-runtime-image</goal>
                        </goals>
                        <configuration>
                            <baseJdk>jdk-9_linux-x64</baseJdk>
                            <modulePath>
                                <path>${project.build.directory}/modules</path>
                            </modulePath>
                            <modules>
                                <module>com.example</module>
                            </modules>
                            <compression>2</compression>
                            <stripDebug>true</stripDebug>
                            <excludedResources>
                                <pattern>glob:/com.example/**</pattern>
                            </excludedResources>
                            <outputDirectory>${project.build.directory}/jlink-image</outputDirectory>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</profile>
```

This creates a modular runtime image (via) jlink,

* taking the modular JARs under _target/modules_ as input
* using `com.example` as the root module for the analyzis of the modules to be included in the image
* compressing the contents and removing debug symbols and
* using _target/jlink-image_ as the output folder.

Two configuration parameters are of specific interest:

* `baseJdk` is used to identify a JDK from which the jmod files (JVM modules) should be taken. This is required if the modular runtime image should target another platform than the one the build is running on. E.g. we may run this build on OS X, but the resulting Docker image  might be Linux-based (we'll use CentOS 7 in the following). The given identifier is used to select exactly one entry from Maven's _toolchains.xml_ file which must look like so:

 ```xml
...
<toolchain>
    <type>jdk</type>
    <provides>
        <version>9</version>
        <vendor>oracle</vendor>
        <id>jdk-9_linux-x64</id>
    </provides>
    <configuration>
        <jdkHome>path/to/jdk-9.0.1_linux-x64</jdkHome>
    </configuration>
</toolchain>
...
```

&nbsp;&nbsp;&nbsp;This requires the JDK for the intended target platform to be downloaded and unpacked to the given `jdkHome`.

* `excludedResources` is used to enable jlink's `ExcludePlugin` which let's you skip specific contents from the resulting modular runtime image. As we'd like to add the actual application in a separate Docker image we can omit it from the jlink image using the `glob:/com.example/**` pattern, i.e. all files from the `com.example` module should be skipped.