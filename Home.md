PAV is a lightweight ontology for tracking **Provenance, Authoring and Versioning**. PAV specializes the W3C provenance ontology [PROV-O](http://www.w3.org/TR/prov-o/) in order to describe authorship, curation and digital creation of online resources.

## Quick start ##

```
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix pav: <http://purl.org/pav/> .
@prefix : <http://example.com/page2#> .

<http://example.com/page2> 
   pav:authoredBy :alice ;
   pav:curatedBy :bob ;
   pav:createdBy :charlie ;
   pav:authoredOn "2012-12-24T15:15:15Z"^^xsd:dateTime ;
   pav:importedOn "2013-03-27T10:06:17Z"^^xsd:dateTime ;
   pav:importedFrom <http://example.com/data2> .
```

  * [PAV Ontology](http://purl.org/pav): http://purl.org/pav
  * [PAV documentation](http://purl.org/pav/html): http://purl.org/pav/html
  * PAV paper: [doi:10.1186/2041-1480-4-37](http://dx.doi.org/10.1186/2041-1480-4-37)
  * [Versions of PAV](Versions)
  * Support: [GitHub issues](https://github.com/pav-ontology/pav/issues), [PAV Google Group](https://groups.google.com/d/forum/pav-ontology)
  * Blog: [Practical Provenance](http://practicalprovenance.wordpress.com/) (Examples and further details)

## Overview ##

[![PAV overview diagram](https://cdn.rawgit.com/pav-ontology/pav/2.3.1/images/pav-overview.svg)](https://github.com/pav-ontology/pav/tree/2.3.1/images)

PAV supplies terms for distinguishing between the different roles of the agents contributing content in current web based systems: contributors, authors, curators and digital artifact creators. The ontology also provides terms for tracking provenance of digital entities that are published on the web and then accessed, transformed and consumed. In order to support broader interoperability, PAV specializes the general purpose [W3C PROV provenance model (PROV-O)](http://www.w3.org/TR/prov-o/).

PAV distinguishes between the data related to the digital artifact - named _Provenance_ - and those related to the actual knowledge creation and therefore to the intellectual property aspects – named _Authoring_. The _Versioning axis describes the evolution of digital entities in time._

Using PAV, descriptions can define the Authors that originate or gave existence to the work that is expressed in the digital resource ([pav:authoredBy](http://purl.org/pav/html#http://purl.org/pav/authoredBy));
curators ([pav:curatedBy](http://purl.org/pav/html#http://purl.org/pav/curatedBy)) who are content specialists responsible for shaping the expression in an appropriate format, and contributors (super-property [pav:contributedBy](http://purl.org/pav/html#http://purl.org/pav/contributedBy)) that provided some help in conceiving the resource or in the expressed knowledge creation/extraction.

These provenance aspects can be detailed with dates using [pav:curatedOn](http://purl.org/pav/html#http://purl.org/pav/curatedOn), [pav:authoredOn](http://purl.org/pav/html#http://purl.org/pav/authoredOn), etc. Further details about the creation activities, such as different authors contributing specific parts of the resource at different dates are out of scope for PAV and should be defined using vocabularies like PROV-O and additional intermediate entities to describe the different states.

For resources based on other resources, PAV allows specification of direct retrieval ([pav:retrievedFrom](http://purl.org/pav/html#http://purl.org/pav/retrievedFrom)), import through transformations ([pav:importedFrom](http://purl.org/pav/html#http://purl.org/pav/importedFrom)) and sources that were merely consulted ([pav:sourceAccessedAt](http://purl.org/pav/html#http://purl.org/pav/sourceAccessedAt)). These aspects can also define the agents responsible using [pav:retrievedBy](http://purl.org/pav/html#http://purl.org/pav/retrievedBy), [pav:importedBy](http://purl.org/pav/html#http://purl.org/pav/importedBy) and [pav:sourceAccessedBy](http://purl.org/pav/html#http://purl.org/pav/sourceAccessedBy). Version information can be specified using [pav:previousVersion](http://purl.org/pav/html#http://purl.org/pav/previousVersion) and [pav:version](http://purl.org/pav/html#http://purl.org/pav/version).

The creation of the digital representation, for instance an RDF graph, can in many cases be different from the authorship of the knowledge, and in PAV this digital creation is specified using [pav:createdBy](http://purl.org/pav/html#http://purl.org/pav/createdBy), [pav:createdWith](http://purl.org/pav/html#http://purl.org/pav/createdWith) and [pav:createdOn](http://purl.org/pav/html#http://purl.org/pav/createdOn).

The goal of PAV is to provide a lightweight, straight forward way to give the essential information about authorship, provenance and versioning, and therefore these properties are described directly on the published resource. As such, PAV does not define any classes or restrict domain/ranges, as all properties are applicable to any online resource.

## Versions ##

See [Versions](Versions) for details.

PAV 2.3 updates PAV 2.2 with [additional versioning properties](https://practicalprovenance.wordpress.com/2016/05/07/tracking-versions-with-pav/).

PAV 2 is based on PAV 1.2 but in a new namespace ( http://purl.org/pav/ ). Terms that are backwards-compatible with 1.2 are indicated in the PAV 2.x ontology using `owl:equivalentProperty`.

The ontology IRI `http://purl.org/pav/` always resolve to the latest version of PAV 2. Particular versionIRIs such as `http://purl.org/pav/2.3` can be used by clients to force `owl:imports` of a particular ontology version - note however that all terms are defined directly in the `http://purl.org/pav/` namespace, e.g. the term `http://purl.org/pav/version`


## Ontology ##

  * Namespace: http://purl.org/pav/
  * [OWL ontology](http://purl.org/pav)
  * [Ontology documentation](http://purl.org/pav/html)

## Support ##

Feel free use the [PAV Google Group](https://groups.google.com/d/forum/pav-ontology) where you can post a Question or join a Discussion.

## Citing ##

To site PAV, please use:

Paolo Ciccarese, Stian Soiland-Reyes, Khalid Belhajjame, Alasdair JG Gray, Carole Goble and Tim Clark: **PAV ontology: Provenance, Authoring and Versioning**. _Journal of Biomedical Semantics_ 2013, **4**:37. [doi:10.1186/2041-1480-4-37](http://dx.doi.org/10.1186/2041-1480-4-37)