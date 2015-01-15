# RAML Mock Server Wiki

## Description

The RAML Mock Server is designed to bring together the mock server functionality of the [MockServer](https://github.com/jamesdbloom/mockserver/) with the specification tooling of the [RAML Specification](https://github.com/raml-org/raml-spec).

The tools used to retrieve and expose API specifications are designed to be extensible to your own needs, with the `RamlSpecification` class capable of being re-implemented in your own design and needs.

Out of the box, the library provides the ability to:

+ Load a RAML specification from your own classpath.
+ Load a RAML specification from the file system.
+ Retrieve a RAML specification from a remote resource (using a handler to define how to load it into a file system location)

## Credits

+ [MockServer](https://github.com/jamesdbloom/mockserver/)
+ [RAML Java Parser](https://github.com/raml-org/raml-java-parser)
+ [Zip4j](http://www.lingala.net/zip4j/)
+ [JSON Schema Validator](https://github.com/fge/json-schema-validator)

## 3rd Party Documentation

+ [MockServer](http://www.mock-server.com)
+ [RAML Specification](https://github.com/raml-org/raml-spec)
+ [JSON Schema](http://json-schema.org)