## Prerequisites

* Java 1.7 or newer
* A JAX-RS 2.0 container, such as Jersey 2.x.
* A Maven Java "war" project that will serve your REST requests. You don't have to use Maven. But the docs here are assuming you are.
* Cayenne 4.0.M2 or newer. Mapping your database and starting Cayenne ServerRuntime is outside the scope of this document. Please refer to the [[corresponding Cayenne docs|http://cayenne.apache.org/docs/3.1/cayenne-guide/index.html]].

_TODO: Since M2 is not officially released as of this writing, LinkRest itself references an unofficial build from ObjectStyle repo. If you configure custom Maven repository per instructions below, you should be able to get it._

## Bootstrap LinkRest

Declare LinkRest Maven repository in your pom.xml (unless you have your own repo proxy, in which 
case add this repo to the proxy):

    <repositories>
        <repository>
            <id>lr-repo</id>
            <name>ObjectStyle LinkRest Repo</name>
            <url>http://maven.objectstyle.org/nexus/content/repositories/linkrestreleases</url>
        </repository>
    </repositories>
    
_TODO: eventually we'll publish LinkRest in Central so the step above will not be needed_
	
Add LinkRest dependency:

    <dependency>
        <groupId>com.nhl.link.rest</groupId>
        <artifactId>link-rest</artifactId>
        <version>1.13</version>
    </dependency>

On application startup assemble LinkRest stack and bootstrap LinkRest JAX RS "feature". A good place to do that is inside your JAX RS Application class. E.g. if your are using Jersey 2 JAX RS container:

    import org.glassfish.jersey.server.ResourceConfig;

    @ApplicationPath("/")
    public class MyApp extends ResourceConfig {
    
        public MyApp() {

            // Start Cayenne
            ServerRuntime cayenneRuntime  = new ServerRuntime("my-cayenne.xml");
    
            // Start LinkRest with default settings.
            // (check out LinkRestBuilder API for more configuration options)
            register(LinkRestBuilder.build(cayenneRuntime));
        }
    }
    