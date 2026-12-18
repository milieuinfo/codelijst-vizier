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
  substappen hoort (bv. *Planteam*) staat in geen enkele volgorde.
- Kenmerken van gebeurtenissen staan in annotaties volgens het [W3C Web Annotation Data
  Model](https://www.w3.org/TR/annotation-model/). Per kenmerk is er één `oa:Annotation` met motivatie `oa:tagging`,
  het kenmerk als tekstuele body (`oa:bodyValue`) en als doel (`oa:hasTarget`) alle gebeurtenissen waarvoor het geldt.
  Een gebeurtenis zonder annotatie heeft het kenmerk niet.

  | annotatie | body | doel: gebeurtenissen die … |
  |---|---|---|
  | `annotatie:juridische-informatie` | juridische informatie | een juridisch gevolg zijn dat de status van het GRUP verandert (vernietiging, schorsing, intrekking, termijnverval, inwerkingtreding) |
  | `annotatie:timing` | timing | een termijn of deadline aangeven (participatieperiode, openbaar onderzoek, …) |

  De annotaties hebben IRI's onder `https://data.omgeving.vlaanderen.be/id/annotation/vizier/`. Het gebruik van `oa:`
  in dit project (keuzes, validatie, onderhoud, SPARQL-voorbeelden) staat in [`docs/annotaties.md`](docs/annotaties.md).

**Samenhang:** het [objectdiagram](docs/voorbeeld/vizier-samenhang.md) toont de samenhang aan de hand van een selectie
uit de codelijst: de eerste twee procedurestappen met hun substappen en gebeurtenissen. De bijbehorende triples staan
in [`vizier-samenhang.ttl`](docs/voorbeeld/vizier-samenhang.ttl).

## Open vragen

Uit de feedback van de werking (december 2026) op de lijst van procedurestappen, substappen en activiteittypes.

### Gekozen substap bij gebeurtenissen die alleen aan een procedurestap gekoppeld waren

De feedback koppelt gebeurtenissen aan een **procedurestap**, het model koppelt ze aan een **proceduresubstap**. Waar de
procedurestap meerdere substappen heeft, is de substap gekozen. Na te kijken door de werking (de links zijn de URI's van de concepten):

| Gebeurtenis | Procedurestap (feedback) | Gekozen substap |
|---|---|---|
| [`participatieperiode`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/participatieperiode), [`participatiemoment`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/participatiemoment) | [`startnota`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/startnota) | [`goedkeuring-startnota-participatieperiode`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/goedkeuring-startnota-participatieperiode) (ongewijzigd) |
| [`participatieperiode`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/participatieperiode), [`participatiemoment`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/participatiemoment) | [`scopingnota`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/scopingnota) | [`opmaak-scopingnota`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/opmaak-scopingnota) |
| [`termijnverval`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/termijnverval) | [`ontwerp`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/ontwerp) | [`voorlopige-vaststelling-openbaar-onderzoek`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/voorlopige-vaststelling-openbaar-onderzoek) |
| [`volledige-vernietiging`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/volledige-vernietiging), [`gedeeltelijke-vernietiging`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/gedeeltelijke-vernietiging), [`intrekking`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/intrekking) | [`ontwerp`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/ontwerp) | [`voorlopige-vaststelling-openbaar-onderzoek`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/voorlopige-vaststelling-openbaar-onderzoek) |
| [`volledige-vernietiging`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/volledige-vernietiging), [`gedeeltelijke-vernietiging`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/gedeeltelijke-vernietiging), [`intrekking`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/intrekking) | [`definitieve-vaststelling`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/definitieve-vaststelling) | [`definitieve-vaststelling-publicatie-bs`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/definitieve-vaststelling-publicatie-bs) |
| [`schorsing`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/schorsing), [`gedeeltelijke-schorsing`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/gedeeltelijke-schorsing) | [`definitieve-vaststelling`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/definitieve-vaststelling) | [`definitieve-vaststelling-publicatie-bs`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/definitieve-vaststelling-publicatie-bs) |
| [`verlengingsbeslissing`](https://data.omgeving.vlaanderen.be/id/concept/vizier/gebeurtenis/verlengingsbeslissing) | [`principiele-vaststelling`](https://data.omgeving.vlaanderen.be/id/concept/vizier/procedurestap/principiele-vaststelling) | [`opmaak-principiele-goedkeuring`](https://data.omgeving.vlaanderen.be/id/concept/vizier/proceduresubstap/opmaak-principiele-goedkeuring) |

Participatieperiode en participatiemoment horen daardoor bij meerdere substappen en staan niet meer in een volgorde
(vroeger: goedkeuring startnota → participatieperiode → participatiemoment).

### Betekenis van de twee ja/nee-kolommen bij de activiteittypes

De kolommen heten in de lijst van de werking (`docs/activiteit.csv`) *juridische informatie* en *timing*. Ze zijn als
annotaties opgenomen (zie [Model](#model)). Wat ze precies betekenen, is niet beschreven; de omschrijving hierboven is
afgeleid uit de waarden:

1. **Juridische informatie**: *ja* bij termijnverval, volledige en gedeeltelijke vernietiging, intrekking, in werking
   getreden, schorsing en gedeeltelijke schorsing. Afgeleid: een juridisch gevolg dat de status van het GRUP verandert.
   Op basis daarvan staat *in werking getreden* niet meer in de volgorde na *aanschrijven eigenaar(s) recht van
   voorkoop*; als die lezing niet klopt, moet dat herbekeken worden.
2. **Timing**: *ja* bij participatieperiode, plenaire vergadering/einddatum adviesperiode, einddatum reacties verslag
   plenaire vergadering, openbaar onderzoek en termijn definitieve vaststelling. Afgeleid: de gebeurtenis geeft een
   termijn of deadline aan. *Is een periode* klopt niet (schorsing is een periode maar *nee*), *wordt berekend* ook niet
   (einddatum reacties en in werking getreden zijn allebei publicatie + 14 dagen, maar verschillen).

Na te kijken door de werking: kloppen deze omschrijvingen? De kolom *tijdstype* (datum of periode) is nog niet in de
codelijst opgenomen.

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
| `src/main/vocab/` | gebruikte vocabularia (SKOS, P-Plan, DCTERMS, FOAF, XKOS, Web Annotation) voor validatie |
| `docs/annotaties.md` | gebruik van W3C Web Annotation (`oa:`) voor kenmerken van gebeurtenissen |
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
