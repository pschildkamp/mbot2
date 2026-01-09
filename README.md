To generate documentation for the Dutch translation:

- `podman run -it -v NL:/documents/ asciidoctor/docker-asciidoctor`
- run `./asciidoctor index.adoc` in container

For English use the following:
- `podman run -it -v ENG:/documents/ asciidoctor/docker-asciidoctor`
- run `./asciidoctor index.adoc` in container