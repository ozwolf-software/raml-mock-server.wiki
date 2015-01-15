The `ZipArchiveHandler` is designed to receive a downloaded zip archive, unpack it into the specified target directory and then return a reference to the target RAML specification file.

It will throw exceptions if there is a problem with the target directory or the expected RAML specification file in the archive could not be found.

## Example Usage

```java
RamlResourceHandler handler = ZipArchiveHandler.handler("target/specifications/remote-service", "apispecs.raml");
```