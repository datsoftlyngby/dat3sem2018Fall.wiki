# Rest with JAX-RS
### Error finding steps
1. check if you have inserted the right Maven dependency:
```xml
<dependency>
    <groupId>com.sun.jersey</groupId>
    <artifactId>jersey-bundle</artifactId>
    <version>1.19.4</version>
</dependency>
```
2. Test your DataFacade
  - jUnit or public static void main to test that your methods are working
3. Simplify your restservice
  - remove / comment out all other methods except one @GET method just returning a string and has no other annotation
    - if that works then add another method that @Produces json and uses gson to produce it
    ```java 
    @GET
    @Path("/allasmap")
    @Produces(MediaType.APPLICATION_JSON)
    public Response getPerson() {
        return Response.ok().entity(gson.toJson(new Person("Henning", 55)).build();
    }
    ```
4. When using postman - allways make sure you have the right MediaType: 