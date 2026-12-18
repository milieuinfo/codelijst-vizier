# Annotaties in de codelijst VIZIER (W3C Web Annotation)

Kenmerken van gebeurtenissen staan in de codelijst als annotaties volgens het
[W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) en de bijbehorende
[Web Annotation Vocabulary](https://www.w3.org/TR/annotation-vocab/) (prefix `oa:`, namespace
`http://www.w3.org/ns/oa#`). Dit document beschrijft hoe en waarom.

## Waarvoor

De lijst van activiteittypes van de werking (`docs/activiteit.csv`) heeft per gebeurtenis twee ja/nee-kolommen:
*juridische informatie* en *timing*. Het zijn geen relaties in de hiërarchie of de volgorde van de procedure, maar
kenmerken die aan een gebeurtenis gehangen worden. Daarom zitten ze niet in de SKOS/P-Plan-structuur zelf, maar in
annotaties die naar de gebeurtenissen wijzen.

| annotatie | body | doel: gebeurtenissen die … |
|---|---|---|
| `annotatie:juridische-informatie` | `juridische informatie` | een juridisch gevolg zijn dat de status van het GRUP verandert (vernietiging, schorsing, intrekking, termijnverval, inwerkingtreding) |
| `annotatie:timing` | `timing` | een termijn of deadline aangeven (participatieperiode, openbaar onderzoek, …) |

De omschrijvingen zijn afgeleid uit de waarden; de werking heeft ze nog niet bevestigd (zie *Open vragen* in de
[README](../README.md#open-vragen)).

## Model

Per kenmerk is er één annotatie:

```turtle
@prefix oa:          <http://www.w3.org/ns/oa#> .
@prefix annotatie:   <https://data.omgeving.vlaanderen.be/id/annotation/vizier/> .
@prefix gebeurtenis: <https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/> .

annotatie:timing a oa:Annotation;
    oa:motivatedBy oa:tagging;
    oa:bodyValue "timing";
    oa:hasTarget gebeurtenis:einddatum-reacties-verslag-plenaire-vergadering,
                 gebeurtenis:openbaar-onderzoek,
                 gebeurtenis:participatieperiode,
                 gebeurtenis:plenaire-vergadering-einddatum-adviesperiode,
                 gebeurtenis:termijn-definitieve-vaststelling.
```

| eigenschap | waarde | betekenis |
|---|---|---|
| `rdf:type` | `oa:Annotation` | het is een annotatie |
| `oa:motivatedBy` | `oa:tagging` | de annotatie hangt een tag aan de doelen ("the user intends to associate a tag with the Target") |
| `oa:bodyValue` | `"juridische informatie"` of `"timing"` | de tag zelf, als tekstuele body |
| `oa:hasTarget` | 1 of meer gebeurtenissen | de gebeurtenissen waarvoor het kenmerk geldt |

Afspraken:

- **Geen annotatie betekent nee.** Een gebeurtenis die geen doel is van `annotatie:timing`, heeft het kenmerk
  *timing* niet. Er zijn geen annotaties voor *nee*.
- **Meerdere doelen per annotatie.** Het datamodel laat dat toe ("There MUST be 1 or more target relationships")
  en legt de betekenis vast: "each Body applies independently to each of the Targets". De tag geldt dus voor elke
  gebeurtenis afzonderlijk, niet voor de groep als geheel. In JSON-LD is `hasTarget` dan een array, in Turtle en
  N-Triples zijn het meerdere triples. De ontologie (`oa.ttl`) legt geen kardinaliteit op `oa:hasTarget` op.
- **IRI's.** Annotaties krijgen een IRI onder `https://data.omgeving.vlaanderen.be/id/annotation/vizier/`, met de
  naam van het kenmerk in kleine letters en koppeltekens.
- **Taal.** `oa:bodyValue` is een gewone `xsd:string`: het vocabularium verbiedt een taaltag en een expliciet
  datatype op die waarde.

### Gekozen en niet gekozen

| keuze | alternatief | waarom deze keuze |
|---|---|---|
| `oa:tagging` met `oa:bodyValue` | `oa:classifying` met als body een concept-IRI | een tag heeft geen eigen concept nodig; het conceptschema bevat enkel de procedure, stappen, substappen en gebeurtenissen |
| 1 annotatie per kenmerk | 1 annotatie per gebeurtenis en kenmerk (12 annotaties) | compacter, en de specificatie geeft meerdere doelen de gewenste betekenis |
| geen `oa:hasBody` | een `oa:TextualBody` als aparte node | `oa:bodyValue` is de kortere vorm voor 1 tekstuele body; beide samen mag niet |
| geen `dcterms:creator`, `dcterms:created` | wel opnemen | aanbevolen, niet verplicht; herkomst en versie staan in de metadata van de dataset |

## Waar het in het project zit

| bestand | rol |
|---|---|
| `src/source/codelijst-source.csv` | 1 rij per annotatie: `_id` (`annotatie:…`), `_type` (`oa:Annotation`), `motivatedBy`, `bodyValue`, `hasTarget` (doelen gescheiden door `\|`) |
| `src/source/context.json` | `motivatedBy`, `bodyValue` en `hasTarget` afgebeeld op `oa:motivatedBy`, `oa:bodyValue` en `oa:hasTarget` |
| `src/source/config.yml` | prefixen `oa:` en `annotatie:` |
| `src/utils/variables.js` | de JSON-LD-frames nemen `oa:Annotation` mee, zodat de annotaties ook in de JSON-, CSV- en parquet-uitvoer staan |
| `vizier-ap-constraints.ttl` | gesloten shape `ons:annotatie` met property shapes `omg_ps:motivatedBy`, `omg_ps:bodyValue` en `omg_ps:hasTarget` |
| `src/main/vocab/org/w3/www/ns/oa/oa.ttl` | de Web Annotation-ontologie, voor validatie met de `ld-vocab` MCP-server |
| `docs/voorbeeld/` | `annotatie:timing` in het uittreksel en het objectdiagram |

De shape `ons:annotatie` controleert bij elke generatie dat een annotatie:

- een IRI onder `https://data.omgeving.vlaanderen.be/id/annotation/vizier/` heeft;
- precies 1 type heeft, `oa:Annotation`;
- precies 1 motivatie heeft, `oa:tagging`;
- precies 1 `oa:bodyValue` heeft, `"juridische informatie"` of `"timing"`;
- minstens 1 doel heeft, en dat elk doel een gebeurtenis is;
- geen andere eigenschappen heeft (gesloten shape).

## Onderhoud

**Een gebeurtenis een kenmerk geven of afnemen:** de gebeurtenis toevoegen aan of schrappen uit de kolom
`hasTarget` van de annotatie in `codelijst-source.csv`, bijvoorbeeld `…|gebeurtenis/openbaar-onderzoek|…`.

**Een nieuw kenmerk toevoegen:**

1. In `codelijst-source.csv` een rij toevoegen met `_id` `annotatie:<naam>`, `_type` `oa:Annotation`,
   `motivatedBy` `oa:tagging`, `bodyValue` met het kenmerk en `hasTarget` met de gebeurtenissen.
2. In `vizier-ap-constraints.ttl` de nieuwe body-waarde toevoegen aan `sh:in` van `omg_ps:bodyValue`.
3. Dit document en de tabel in de README bijwerken.

Daarna `pnpm run create_skos` draaien en de gegenereerde bestanden committen.

## Opvragen

Alle gebeurtenissen met het kenmerk *timing*:

```sparql
PREFIX oa:   <http://www.w3.org/ns/oa#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?gebeurtenis ?label WHERE {
  ?annotatie a oa:Annotation ;
             oa:motivatedBy oa:tagging ;
             oa:bodyValue "timing" ;
             oa:hasTarget ?gebeurtenis .
  ?gebeurtenis skos:prefLabel ?label .
}
ORDER BY ?label
```

Per gebeurtenis ja of nee voor elk kenmerk, zoals in de lijst van de werking:

```sparql
PREFIX oa:     <http://www.w3.org/ns/oa#>
PREFIX skos:   <http://www.w3.org/2004/02/skos/core#>
PREFIX p-plan: <http://purl.org/net/p-plan#>

SELECT ?label ?juridischeInformatie ?timing WHERE {
  ?gebeurtenis a p-plan:Step ;
               skos:prefLabel ?label .
  FILTER NOT EXISTS { ?gebeurtenis a p-plan:MultiStep }
  BIND (EXISTS { ?a oa:bodyValue "juridische informatie" ; oa:hasTarget ?gebeurtenis } AS ?juridischeInformatie)
  BIND (EXISTS { ?a oa:bodyValue "timing" ; oa:hasTarget ?gebeurtenis } AS ?timing)
}
ORDER BY ?label
```

In de JSON-LD-uitvoer (`vizier.jsonld`) ziet een annotatie er zo uit:

```json
{
  "id": "annotatie:juridische-informatie",
  "_type": ["oa:Annotation"],
  "bodyValue": "juridische informatie",
  "hasTarget": [
    "gebeurtenis:gedeeltelijke-schorsing",
    "gebeurtenis:gedeeltelijke-vernietiging",
    "gebeurtenis:in-werking-getreden",
    "gebeurtenis:intrekking",
    "gebeurtenis:schorsing",
    "gebeurtenis:termijnverval",
    "gebeurtenis:volledige-vernietiging"
  ],
  "motivatedBy": "oa:tagging"
}
```

## Bronnen

- [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/), W3C Recommendation
- [Web Annotation Vocabulary](https://www.w3.org/TR/annotation-vocab/), W3C Recommendation
- [oa.ttl](http://www.w3.org/ns/oa.ttl), de ontologie
