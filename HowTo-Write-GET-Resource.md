In a resource class you need to get a hold of ILinkRestService to perform any operations. It is stored in injectable JAX RS Configuration class:

    @Path("address")
    public class AddressResource {
        
        @Context
        private Configuration config;
        
        @GET
        public DataResponse<Address> getAddresses(@Context UriInfo uriInfo) {
            // execute a generic select. 
            // All details are passed by the client in UriInfo
            return LinkRest.select(Address.class, config).uri(uriInfo).select();
        }   
    }