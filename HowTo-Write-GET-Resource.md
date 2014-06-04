In a resource class you need to get a hold of ILinkRestService to perform any operations. It is stored in injectable JAX RS Configuration class:

    @Path("address")
    public class AddressResource {
        
        @Context
        private Configuration config;
        
        private ILinkRestService getLinkRest() {
            // find ILinkRestService in Configuration properties
            return LinkRestRuntime.service(ILinkRestService.class, config);
        }
        
        @GET
        public DataResponse<Address> getAddresses(@Context UriInfo uriInfo) {
            // execute a generic select. All details are passed by the client in UriInfo
            return getLinkRest().forSelect(Address.class).with(uriInfo).select();
        }
        
    }
    
A note on injection. If your container supports @Inject annotation, you may inject ILinkRestService singleton in resources directly, instead of looking it up in Configuration. The service is accessible via LinkRestRuntime:

    ILinkRestService linkRest = lrRuntime.service(ILinkRestService.class);
    
Consult your JAX RS provider documentation on how to make this object available for injection.