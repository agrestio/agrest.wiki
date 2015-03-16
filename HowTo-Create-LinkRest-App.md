## Prerequisites

* Java 1.7 or newer
* A JAX-RS 2.0 container, such as Jersey 2.x.
* A Maven Java "war" project that will serve your REST requests. You don't have to use Maven. But the docs here are assuming you are.
* Cayenne 4.0.M2 or newer. Mapping your database and starting Cayenne ServerRuntime is outside the scope of this document. Please refer to the [[corresponding Cayenne docs|http://cayenne.apache.org/docs/3.1/cayenne-guide/index.html]].

## Bootstrap LinkRest
	
Add LinkRest dependency:

    <dependency>
        <groupId>com.nhl.link.rest</groupId>
        <artifactId>link-rest</artifactId>
        <version>1.14</version>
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
    