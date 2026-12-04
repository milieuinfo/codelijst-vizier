# codelijst-vizier

## Samenvatting

Codelijst van de procedure voor de opmaak van een gewestelijk ruimtelijk uitvoeringsplan (GRUP), zoals die in VIZIER
gevolgd wordt: de procedurestappen, hun substappen en de gebeurtenissen op de tijdlijn. De codelijst is opgesteld
binnen het kader van het OSLO thema omgeving. Dit project bevat ook de tools om de lijst te beheren en om te zetten naar
webformaten.

De procedurestappen volgen de fasen van het geïntegreerde planningsproces uit de Vlaamse Codex Ruimtelijke Ordening
(VCRO, art. 2.2.4 en 2.2.7 tot 2.2.11). De substappen en gebeurtenissen zijn een aanvulling van de werking.

## Model

Alle concepten zitten in één SKOS-conceptschema, `conceptscheme:vizier`. De hiërarchie wordt tegelijk met
[SKOS](https://www.w3.org/TR/skos-reference/) en [P-Plan](http://purl.org/net/p-plan) uitgedrukt:

| niveau | concept | p-plan | notatie | `p-plan:isStepOfPlan` = `skos:broader` |
|---|---|---|---|---|
| 0 | `procedure/grup` (enig topconcept) | `Plan` | – | – |
| 1 | `procedurestap/…` | `MultiStep` | `1` … `7` | de procedure |
| 2 | `proceduresubstap/…` | `MultiStep` | `1.1`, `1.2`, … | een procedurestap |
| 3 | `gebeurtenis/…` | `Step` | – | een of meer proceduresubstappen |

- Een `p-plan:MultiStep` is tegelijk een `p-plan:Plan` en een `p-plan:Step`: een (sub)stap is zelf het plan van de
  stappen eronder.
- `p-plan:isStepOfPlan` en `skos:broader` wijzen altijd naar hetzelfde concept.
- De volgorde binnen een plan staat in `p-plan:isPrecededBy`, waar die gekend is. Een gebeurtenis die bij meerdere
  substappen hoort (bv. *Verslag planteam*) staat in geen enkele volgorde.

**Samenhang:** het [objectdiagram](docs/voorbeeld/vizier-samenhang.md) toont de samenhang aan de hand van een selectie
uit de codelijst: de eerste twee procedurestappen met hun substappen en gebeurtenissen. De bijbehorende triples staan
in [`vizier-samenhang.ttl`](docs/voorbeeld/vizier-samenhang.ttl).

## TODO

- [ ] In `src/source/config.yml` de `TODO`-waarden onder `metadata.dataset` invullen: `description` en `provenance.label`; `title` nakijken.
- [ ] In `src/source/config.yml` nagaan of `theme` (eurovoc, gemet, ...) en `spatial` passen voor deze codelijst.
- [ ] Nakijken of de `LICENSE` (GPL v3) de juiste licentie is.

## Structuur

| Pad | Inhoud |
|-----|--------|
| `src/source/codelijst-source.csv` | bron van de codelijst (1 rij per conceptschema of concept) |
| `src/source/config.yml` | configuratie: namespaces, prefixen, DCAT-metadata van dataset en distributies |
| `src/source/context.json` | JSON-LD context die de CSV-kolommen op RDF-termen afbeeldt |
| `src/main/resources/be/vlaanderen/omgeving/data/id/conceptscheme/vizier/` | gegenereerde codelijst (ttl, nt, jsonld, json, csv, parquet) |
| `src/main/resources/be/vlaanderen/omgeving/data/id/ontology/vizier-ap-constraints/` | applicatieprofiel: SHACL Core-shapes waartegen de codelijst gevalideerd wordt |
| `src/main/shapes/…/vizier-ap-sparql-constraints.ttl` | aanvullende SHACL-SPARQL-constraints: notaties, lussen in de volgorde, unieke labels |
| `src/main/rules/…/vizier-rules.n3` | N3-regels bij het genereren: `skos:broader` afgeleid uit `p-plan:isStepOfPlan` |
| `src/main/rules/…/domain-range-subproperty.rules` | Jena-inferentieregels (domain, range, subproperty, inverse) voor validatie |
| `src/main/vocab/` | gebruikte vocabularia (SKOS, P-Plan, DCTERMS, FOAF, XKOS) voor validatie |
| `docs/voorbeeld/` | selectie uit de codelijst en objectdiagram van de [samenhang](docs/voorbeeld/vizier-samenhang.md) |
| `docs/` | bronmateriaal: overzicht VIZIER-codelijsten (svg) en de VCRO (html) |

## Gebruik

### Voeg een definitie van een nieuw concept toe aan $PROJECT_HOME/src/source/codelijst-source.csv

Vul per concept minstens `inScheme`, `prefLabel` en `isStepOfPlan` in, en zo mogelijk `isPrecededBy`.
Procedurestappen en substappen krijgen ook een `notation`. `skos:broader` staat niet in de CSV: het wordt afgeleid
uit `isStepOfPlan` door de N3-regel in `src/main/rules/be/vlaanderen/omgeving/data/id/rule/vizier-rules.n3`.

### Voer het transformatiescript uit:
```
cd $PROJECT_HOME
pnpm run create_skos
```

Het script valideert tegen de SHACL Core-shapes. De SPARQL-constraints worden alleen gecontroleerd door de
`ld-vocab` MCP-server (Jena, zie `.mcp.json`).

### Run een maven build (testen worden uitgevoerd en metadata aangemaakt)
```
cd $PROJECT_HOME
mvn clean install
```

## Dependencies

**_nodejs_**

### Installeer libraries in package.json (met pnpm, versie vastgelegd in `packageManager`)
```
cd $PROJECT_HOME
pnpm install
```
