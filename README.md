# rdf-tests

This repository contains the test suites for a number of specifications related to RDF and SPARQL.

It is meant to be managed by the Working Group(s) in charge of the corresponding specifications,
and maintained by the [RDF Tests Community Group] for specifications having no active Working Group.

Currently, the test suites for RDF ([rdf/](rdf/)) and SPARQL ([sparql/](sparql/)) are jointly managed by the [RDF & SPARQL Working Group] and the CG.

To view (HTML) files can be [read directly](https://w3c.github.io/rdf-tests/).

The index.html files published on GitHub pages are stored in the `gh-pages` branch and automatically built by the CI using a Ruby tool-chain based on the corresponding manifest.ttl files. Update using `rake`. Requires Ruby, rdf-turtle and json-ld gems to be installed.

[RDF Tests Community Group]: https://www.w3.org/groups/cg/rdf-tests/
[RDF & SPARQL Working Group]: https://www.w3.org/groups/wg/rdf-star/
