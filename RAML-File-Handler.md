The `RamlFileHandler` is designed to receive a single RAML specification from a remote location and place it into the specified target directory before returning a reference to that specification file.

## Example Usage

```java
RamlResourceHandler handler = RamlFileHandler.handler("target/specifications/remote-service");
```