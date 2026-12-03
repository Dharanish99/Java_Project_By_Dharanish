# Java OCR and document search
A Java 17 CLI that sends documents through OCR, stores results in MySQL, and indexes searchable content in Elasticsearch.
## Setup and demo
Review the connection and OCR configuration in [the services](src/main/java/com/ocrsearch/service) and install JDK 17, Maven, Tesseract language data, MySQL and Elasticsearch. Build with `mvn package`. Use a local disposable database and one synthetic image document to demonstrate import, listing and keyword search.
## Implementation and next steps
[CLI entry point](src/main/java/com/ocrsearch/Main.java) and [Maven configuration](pom.xml). Externalize machine-specific settings, validate clean setup and add a repeatable OCR fixture.
