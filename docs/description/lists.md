---
layout: default
title: Lists as part of narrative description
parent: Description
nav_order: 4
permalink: /docs/description/lists
---

# Lists as part of narrative description

**Schema:** 
EAC-CPF 3, EAS

**Context:** 
Using lists in the context of narrative descriptions to structure information

**Description:** Narrative elements—as in Example 1— enable the creation of chronological lists using repeated `<narrativeEvent>` elements. In other narrative elements—as in Examples 2 and 3—the encoder may either use `<p>` elements defined within the current EAS schema or `<formattingExtension>` to wrap XHTML content. `<formattingExtension>` provides the option to embed external namespaces directly within the source file when complex formatting is required. It should preferably be used for embedding XHTML data. Please see the `<formattingExtension>` page regarding use. Example 4 shows an encoded multi-level list with `<formattingExtension>`.

## Examples
- [Example 1: Chronological list used in a biographical/historical note](#example-1)
- [Example 2: Formatted list used in a biographical/historical note](#example-2)
- [Example 3: Formatted list used in a structure or genealogy note](#example-3)
- [Example 4: Multi-level formatted list used in a structure or genealogy note](#example-4)


### Example 1
A chronological list within `<narrativeEvent>`

EAS
```
<biogHist>
    <narrativeEvent>
        <date standardDate="1850?" certainty="uncertain" calendar="gregorian" era="ce">c.1850</date>
        <placeName>London, England</placeName>
        <eventDescription>Born in London circa 1850.</eventDescription>
    </narrativeEvent>
    <narrativeEvent>
        <date notBefore="1873">1873</date>
        <placeName>Edinburgh, Scotland</placeName>
        <eventDescription>Completed medical degree at the University of Edinburgh.</eventDescription>
    </narrativeEvent>
    <narrativeEvent>
        <date notAfter="1921">until 1921</date>
        <placeName>York, England</placeName>
        <eventDescription>Practiced medicine in York, England.</eventDescription>
    </narrativeEvent>
</biogHist>
```

### Example 2
A formatted list using `<formattingExtension>` within `<biogHist>`

EAS
```
<biogHist>
    <formattingExtension>
       <xhtml:div>
          <xhtml:h3>Legal and academic career</xhtml:h3>
          <xhtml:ol>
             <xhtml:li>Clerkship for Judge Edmund L. Palmieri, U.S. District Court for the Southern District of New York</xhtml:li>
             <xhtml:li>Research associate and associate director of the Columbia Law School Project on International Procedure</xhtml:li>
             <xhtml:li>Professor at Rutgers Law School</xhtml:li>
             <xhtml:li>Co-founder of the Women's Rights Law Reporter</xhtml:li>
             <xhtml:li>Professor at Columbia Law School</xhtml:li>
             <xhtml:li>Fellow of the Center for Advanced Study in the Behavioral Sciences at Stanford University</xhtml:li>
             <xhtml:li>Co-founder of the Women's Rights Project at the American Civil Liberties Union</xhtml:li>
             <xhtml:li>Judge on the District of Columbia Circuit of the U.S. Court of Appeals</xhtml:li>
             <xhtml:li>Judge on the U.S. Supreme Court</xhtml:li>
          </xhtml:ol>             
       </xhtml:div>
        </formattingExtension>
</biogHist>
```

### Example 3
A formatted list using `<formattingExtension>` within `<structureOrGenealogy>`

EAC-CPF
```
<structureOrGenealogy>
    <formattingExtension>
       <xhtml:div>
          <xhtml:h3>Principal organs</xhtml:h3>
          <xhtml:ol>
             <xhtml:li>The General Assembly</xhtml:li>
             <xhtml:li>The Security Council</xhtml:li>
             <xhtml:li>The Secretariat with the Secretary-General</xhtml:li>
             <xhtml:li>The Economic and Social Council</xhtml:li>
             <xhtml:li>The International Council of Justice</xhtml:li>
             <xhtml:li>The Trusteeship Council</xhtml:li>
          </xhtml:ol>
       </xhtml:div>
    </formattingExtension>
</structureOrGenealogy>
```

### Example 4
A multi-level formatted list using `<formattingExtension>` within `<structureOrGenealogy>`

EAC-CPF
```
<structureOrGenealogy>
  <formattingExtension>
    <xhtml:div>
      <xhtml:h3>Children and grandchildren of Johann Sebastian Bach and Maria Barbara Bach</xhtml:h3>
      <xhtml:ul>
        <xhtml:li>Catharina Dorothea Bach</xhtml:li>
        <xhtml:li>Wilhelm Friedemann Bach
          <xhtml:ul>
            <xhtml:li>Friederica Sophia Bach</xhtml:li>
            <xhtml:li>Two sons who did not live past infancy</xhtml:li>
          </xhtml:ul>
        </xhtml:li>
        <xhtml:li>Carl Philipp Emanuel Bach
          <xhtml:ul>
            <xhtml:li>Johann Adam Bach</xhtml:li>
            <xhtml:li>Anna Carolina Philippina Bach</xhtml:li>
            <xhtml:li>Johann Sebastian Bach ("the Younger")</xhtml:li>
            <xhtml:li>Other children who did not live to adulthood</xhtml:li>    
          </xhtml:ul>
        </xhtml:li>
        <xhtml:li>Johann Gottfried Bernhard Bach</xhtml:li>
        <xhtml:li>Three more children who did not live to their first birthday</xhtml:li>
      </xhtml:ul>
      <xhtml:h3>Children and grandchildren of Johann Sebastian Bach and Anna Magdalena Wilcken</xhtml:h3>
      <xhtml:ul>
        <xhtml:li>Gottfried Heinrich Bach</xhtml:li>
        <xhtml:li>Johann Christoph Friedrich Bach
          <xhtml:ul>
            <xhtml:li>Anna Philippiana Friederica Bach</xhtml:li>
            <xhtml:li>Wilhelm Friedrich Ernst Bach
              <xhtml:ul>
                <xhtml:li>Carolina Auguste Wilhelmine Bach</xhtml:li>
                <xhtml:li>Juliane Friederica Bach</xhtml:li>
              </xhtml:ul>
            </xhtml:li>
            <xhtml:li>Christine Luise Bach</xhtml:li>
          </xhtml:ul>
        </xhtml:li>
        <xhtml:li>Johann Christian Bach</xhtml:li>
        <xhtml:li>Elisabeth Juliane Friederica Bach
          <xhtml:ul>
            <xhtml:li>Johann Sebastian Altnickol</xhtml:li>
          </xhtml:ul>
        </xhtml:li>
        <xhtml:li>Johanna Carolina Bach</xhtml:li>
        <xhtml:li>Regina Susanna Bach</xhtml:li>
        <xhtml:li>Six more children who did not live to adulthood</xhtml:li>
      </xhtml:ul>
    </xhtml:div>
  </formattingExtension>
</structureOrGenealogy>
```