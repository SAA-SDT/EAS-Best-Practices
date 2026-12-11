---
layout: default
title: Entities in EAD
parent: Names or identity
nav_order: 1
permalink: /docs/names-or-identity/entities-in-ead
---

# Entities in EAD
{: .no_toc }
This includes entities that are primarily described in EAD, i.e. record resources (collections, series, files, items, etc.) as well as their instantiations. It also includes entities that are named in EAD as being related to the record resources, but would be described in the sibling standards EAC-CPF (for agents) or EAC-F (for functions).

**Schema:**
EAD 4.0 (for `<unitTitle>` and `<title>`); EAS (for `<label>`)

**Context:**
Encoding the names of record resources and related entities

**Description:**
EAD 4.0 maintains its well-known hierarchical structure in describing record resources, but at the same time takes a more entity-based approach when describing the contexts of those resources. All of these can be named in order to be identifiable, though there are slightly different approaches depending on the type of entity. 

## Sections
{: .no_toc .text-delta }

1. TOC
{:toc}

* * *

## Record resources
For record resources, the central entities described fully in EAD, it is recommended to use the element `<unitTitle>` within `<identificationData>` of `<archDesc>` and the `<c>` elements (numbered and unnumbered) to provide a name and ensure the record resource can easily be found. To identify any instantiation of a finding aid about the archival materials encoded in the EAD instance (see the chapter “Archival description and finding aids” for more details), use the optional `<title>` element within `<findAidDesc>`.

* * *

## Contextual entities
EAD 4.0 includes dedicated entity elements to identify entities related to the record resources and to provide further information about the relationship between the record resources and those entities. `<agent>`, `<place>`, and the more generic `<relation>` are shared elements, while `<formAvailable>` and `<function>` are specific to EAD 4.0. 
_Please note that, especially for `<agent>` and `<function>`, any more detailed description of the related entities themselves would be expected in other formats, i.e. EAC-CPF or EAC-F._

* * *

## Multilinguality and typing
Names might exist in different languages and each variation or type of a name might fulfil a specific function in its description context. Therefore, `<unitTitle>`, `<title>`, and `<label>` are all repeatable to allow for the encoding of several, parallel names. Use the attribute `@languageOfElement` to distinguish between various versions of the name in different languages. Use the attribute `@localType` to identify types of names or titles such as the following:
- the original name versus a translation; 
- an authorized form of the name versus an alternative form of the name;
- the main title versus a subtitle;
- the title given to a record resource by its creator versus the archival title;
- the preferred form of a name among several options.

* * *

## Example 1: The title of a record resource that exists in two official languages. 
The attribute `@languageOfElement` is used to distinguish between both language versions.
```xml
<c>
  <identificationData>
    <unitTitle languageOfElement="ger">Schweizerische Fernsehsendungen über den Empfangsstaat</unitTitle>
    <unitTitle languageOfElement="fre">Émissions de la télévision suisse sur l'État de résidence</unitTitle>
  </identificationData>
</c>
```

* * *

## Example 2: The title of a finding aid along with a subtitle and a series publication title. 
The attribute `@localType` is used to distinguish between the different types of titles with the values used in the attribute having been declared in `<localTypeDeclaration>` under `<control>`, which is referenced in each `<title>` element. 

The example has been adapted from the EADiva entries on the EAD3 elements `<titlestmt>`[(https://eadiva.com/titlestmt/)](https://eadiva.com/titlestmt/) and `<seriesstmt>` [(https://eadiva.com/seriesstmt/)](https://eadiva.com/seriesstmt/) originally created by Ruth Kitchin Tillman.
```xml
<control>
  ...
  <localTypeDeclaration id="titles">
    <reference>Institutional Guide for Archival Description, Annex A - Types of Titles</reference>
  </localTypeDeclaration>
...
</control>
<findAidDesc>
  <title localType="mainTitle" localTypeDeclarationReference="titles">
    <part>Guide to Quilting Technologies Department Records, 1978-2020</part>
    <part localType="edition" localTypeDeclarationReference="titles">2nd edition</part>
  </title>
  <title localType="subtitle" localTypeDeclarationReference="titles">
    <part>A guide to the records of the Quilting Technologies Department at Piecemaking University</part>
  </title>
  <title localType="seriesTitle" localTypeDeclarationReference="titles">
    <part>Piecemaking University Departmental Records, 13</part>
  </title>
</findAidDesc>
```

* * *

## Example 3: The name of an agent provided in several languages. 
The attribute `@languageOfElement` is used to distinguish between the different language versions, while the attribute `@localType` is used to distinguish between, in this case, the name in the agent’s native language and authorized as well as alternative translations of the name. The values used in `@localType` have been declared in `<localTypeDeclaration>` under `<control>`, which is referenced in each `<label>` element.
```xml
<control languageEncoding="iso639-1">
  ...
  <localTypeDeclaration id="names">
    <reference>Institutional Guide for Archival Description, Annex B - Types of Names</reference>
  </localTypeDeclaration>
  ...
</control>
...
<agent>
  <label languageOfElement="de" localType="native" localTypeDeclarationReference="names">Arendt, Hannah</label>
  <label languageOfElement="en" localType="translationAuthorized" localTypeDeclarationReference="names">Arendt, Hannah</label>
  <label languageOfElement="ja" localType="translationAlternative" localTypeDeclarationReference="names">アーレント, ハナ</label> 
</agent>
```