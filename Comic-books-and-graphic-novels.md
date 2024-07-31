

# Comic books and graphic novels

Comic books and graphic novels are narrative works told through the medium of sequential art: a storytelling method combining text and images. These publications can be stand-alone, novel-length works (e.g. Watchmen by Alan Moore), or serializations that tell stories across multiple issues, volumes, and series (e.g. [Daredevil [1964] #67](https://www.comics.org/issue/23651/) by Marvel Comics).

<div align="center">
<img src="https://raw.githubusercontent.com/dcmi/openwemi/main/examples/comics/openwemi-daredevil-ex0.png" width="800" height="auto" />
</div>

## Works and manifestations

The example below uses OpenWEMI classes to describe the _abstract notion_ of a specific comic story or issue (`openwemi:Work`) and a specific manifestation or _physical embodiment_ (`openwemi:Manifestation`) of that story, i.e. the printed publication that appeared on newstands in 1964, represented by the incorporated [Grand Comics Database](https://comics.org) (GCD) record (`openwemi:manifestedBy`).

```
@base <http://example.org/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix gcd_issue: <https://www.comics.org/issue/> .
@prefix openwemi: <https://ns.dublincore.org/openwemi/> .

[ 
  a openwemi:Work ;
  dcterms:title "Daredevil (1964) #67" ; 
  openwemi:manifestedBy gcd_issue:23651 ;
] .

comics_issue:23651 a openwemi:Work, openwemi:Manifestation .
```
## Expressions (translations, etc.)

Comics are often translated in several languages, and re-printed and re-published in multiple countries. In the example below, [Daredevil (1964) #67](https://www.comics.org/issue/23651/) is linked to its translation (`openwemi:Expression`) [Diabólico (1981) #67](https://www.comics.org/issue/23651) using `openwemi:expressedBy`.

```
@base <http://example.org/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix gcd_issue: <https://www.comics.org/issue/> .
@prefix openwemi: <https://ns.dublincore.org/openwemi/> .

[ 
  a openwemi:Work ;
  dcterms:title "Daredevil (1964) #67" ; 
  openwemi:manifestedBy gcd_issue:23651 ;
] .

gcd_issue:23651 a openwemi:Work, openwemi:Manifestation ;
  openwemi:expressedBy gcd_issue:505288 .

gcd_issue:505288 a openwemi:Work, openwemi:Expression, openwemi:Manifestation ;
  dcterms:title "Diabólico (1964) #67" .
```

## Items

In addition to libraries and bookstores, comic books and graphic novels can be found in many public, private, and personal collections. This includes an active market for comics, especially rare and unique materials, where the condition of specific issues or copies (i.e. _instantiations_ of specific works) is particularly important, and specific items can be certifed by a guarantor and assigned a unique number for identification and tracking. In the example below a specific copy (`openwemi:Item`) of [Daredevil (1964) #67](https://www.comics.org/issue/23651/) is identified below (`openwemi:instantiatedBy`).

```
@base <http://example.org/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix gcd_issue: <https://www.comics.org/issue/> .
@prefix openwemi: <https://ns.dublincore.org/openwemi/> .

[ 
  a openwemi:Work ;
  dcterms:title "Daredevil (1964) #67" ; 
  openwemi:manifestedBy gcd_issue:23651 ;
] .

gcd_issue:23651 a openwemi:Work, openwemi:Manifestation ;
  openwemi:expressedBy gcd_issue:505288 ;
  openwemi:instantiatedBy [
    dcterms:identifier "0198524001"
  ] .
```
## Aligning with domain vocabulary and ontology

While OpenWEMI provides a solid foundation for organizing comic works, their expressions and manifestations, and specific items, the OpenWEMI classes can be sub-classed to or aligned with domain-specific vocabulary and ontology for enhanced, detailed semantics. In the example below, elements from the [Comic Book Ontology](https://comicmeta.org/cbo) (CBO) have been aligned with their equivalent OpenWEMI classes and relationships, demonstrating how the generalized vocabulary terms of OpenWEMI can be utilized alongside domain-specific metadata.

```
@base <http://example.org/> .
@prefix cbo: <http://comicmeta.org/cbo/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix gcd_issue: <https://www.comics.org/issue/> .
@prefix openwemi: <https://ns.dublincore.org/openwemi/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

## work / manifestation

cbo:Series rdfs:subClassOf openwemi:Work, openwemi:Manifestation .
cbo:Volume rdfs:subClassOf openwemi:Work, openwemi:Manifestation .
cbo:Issue rdfs:subClassOf openwemi:Work, openwemi:Manifestation .

## item

cbo:Copy rdfs:subClassOf openwemi:Item .
cbo:Artwork rdfs:subClassOf openwemi:Item .

## item properties

cbo:copy rdfs:subPropertyOf openwemi:instantiates .

## comic issue

gcd_issue:23651 a cbo:Issue ;
  dcterms:title "Daredevil (1964) #67" ; 
  cbo:issueNumber "67"
  cbo:copy [
    cbo:certNumber "0198524001"
  ] .
```Comic books and graphic novels (WIP...)

## References
[1] Grand Comics Database (GCD) - https://comics.org  
[2] Comic Book Ontology (CBO) - https://comicmeta.org/cbo  


