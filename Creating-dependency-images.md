As pointed out in [multiple](https://blog.jdriven.com/2017/11/modular-java-9-runtime-docker-alpine/) [blog posts](https://blog.dekstroza.io/building-minimal-docker-containers-with-java-9/), Java 9 modular runtime images created via jlink are a great way for distributing Java apps in Docker containers.
Instead of shipping a full JRE, such modular runtime image will just contain the JVM modules your app actually needs, resulting in smaller images.

But in a way, such modular runtime images are like a fat JARs, they can become rather big themselves, resulting in longer times to build and distribute them. Therefore _dependency images_ take the idea one step further and split things up into two separate Docker images:

* A Docker base image which contains a modular runtime image _only_ comprising of your application's dependencies (JVM modules and 3rd party)
* A Docker image with the actual application, which is derived from the base image and _only_ contains your application module(s)

As the dependencies of your application are going to change much less frequently than your application code itself, the base image needs to be rebuilt only rarely. Whereas the application image will be rebuilt whenever you apply changes to your app. But as this image is rather small (all the dependencies are in the base image), it is very quick to built and distribute e.g. in a Kubernetes cluster.