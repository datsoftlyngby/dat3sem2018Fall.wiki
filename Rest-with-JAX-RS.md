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
4. When using postman - allways make sure you have 
   1. the right MediaType  
   2. added json to your request body like it shows in this image:  
![](media/postman.bmp)
5. If nothing else works
   1. create a new project in netbeans.
   2. new Restful webservce from Patterns
   3. insert dependency in Maven
   4. test your restservice @GET method from the browser
   5. Gradually move each desired method over and keep testing while you do it. You should now find what is wrong.