There are times when specifications for another service are published in a remote location (such as a Nexus artifact repository or even as a resource on a live instance).

By using a `RemoteSpecification` instance, it will retrieve the archive and use the provided handler to expose the specification locally.

There are two types of resource handlers available in the library, though you can implement your own version of the `RamlResourceHandler` interface if you need something to suit your own needs.

+ `RamlFileHandler` - [Information](RAML File Handler) - If the remote resource is a single RAML specification file, this handler will simply move the downloaded resource to the specified target directory (eg. `target/specifications/other-service`).
+ `ZipArchiveHandler` - [Information](Zip Archive Handler] - If the remote resource uses the zip protocol for packaging (potentially if the specification involves a number of sub-document imports), this handler will unpack the zip into the specified target directory and load the specified root document from that directory.

You can also implement your own version of the interface if the remote specification does not match the above patterns (see [here](Custom Resource Handler)).

## Example Usage

```java
RamlSpecification specification = new RemoteSpecification(
                 "my-service", 
                 "http://test.com/specifications.zip"
                 ZipArchiveHandler.handler("target/specifications/test-service", "specs.yml")
);
```

## Example Unit Test

```java
public class MySpecificationTest {
    @Rule
    public MockServerRule server = new MockServerRule(5000, this);

    private final static RamlSpecification SPECIFICATION = new RemoteSpecification(
                 "my-service", 
                 "http://test.com/specifications.zip"
                 ZipArchiveHandler.handler("target/specifications/test-service", "specs.yml")
    );

    @BeforeClass
    public static void setUpClass() {
        SPECIFICATION.initialize();
    }

    @Test
    public void shouldInteractWithServiceCorrectly() {
        MockServiceClient client = new MockServiceClient("localhost", 5000);

        client.when(
            request()
                .withPath("/hello/world")
                .withMethod("GET")
                .withHeaders(
                    new Header(HttpHeaders.ACCEPT, "text/plain"),
                    new Header(HttpHeaders.AUTHORIZATION, "Basic TOKEN1234")
                )
        ).respond(
            response()
                .withStatusCode(200)
                .withHeaders(
                    new Header(HttpHeaders.CONTENT_TYPE, "text/plain"
                )
                .withBody("Hello World!")
        );

        Client testClient = Client.create(new DefaultClientConfig());

        ClientResponse response = testClient.resource("http://localhost:5000/hello/world").get(ClientResponse.class);

        try {
            assertThat(response.getStatus(), is(200));
            assertThat(response.getHeaders().getFirst(HttpHeaders.CONTENT_TYPE), is("text/plain"));
            assertThat(response.getEntity(String.class), is("Hello world!"));
        } finally {
            response.close();
        }
    }

    RamlSpecification.Result specificationResult = SPECIFICATION.obeyedBy(client);

    assertTrue(specificationResult.getFormattedErrorMessage(), specificationResult.isValid());
}
```