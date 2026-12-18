# Samenhang codelijst VIZIER: objectdiagram

Objectdiagram van de selectie in [`vizier-samenhang.ttl`](vizier-samenhang.ttl): de eerste 2 procedurestappen van de
GRUP-procedure (voorbereiding → startnota) met hun substappen en gebeurtenissen. Elke triple uit die selectie komt
letterlijk voor in `src/main/resources/be/vlaanderen/omgeving/data/id/conceptscheme/vizier/vizier.ttl`.

Leeswijzer:

- Elk blok is één concept (object): bovenaan de IRI, daaronder het type (p-plan-klasse) en de belangrijkste waarden.
- **Volle pijl**: `p-plan:isStepOfPlan` én `skos:broader`. Die twee wijzen altijd naar hetzelfde concept, dus het
  diagram toont ze als één pijl. De omgekeerde `skos:narrower` is weggelaten.
- **Stippelpijl**: `p-plan:isPrecededBy`, de volgorde binnen hetzelfde plan.
- Alle concepten zitten in `conceptscheme:vizier` (`skos:inScheme`). Om het diagram leesbaar te houden is alleen de
  relatie topconcept ↔ schema getekend.
- Alle concepten zijn ook `skos:Concept`. Een `p-plan:MultiStep` is tegelijk `p-plan:Plan` en `p-plan:Step`: een
  (sub)stap is zelf het plan van de stappen eronder.
- `gebeurtenis:planteam` hoort bij meerdere substappen. Daarom heeft het meerdere bredere concepten en staat het in
  geen enkele volgorde. Hetzelfde geldt voor `gebeurtenis:participatieperiode` en `gebeurtenis:participatiemoment`:
  die horen ook bij `substap:opmaak-scopingnota`, die buiten deze selectie valt en niet getekend is.
- `annotatie:timing` is een annotatie volgens het W3C Web Annotation Data Model: het kenmerk *timing* met als doel
  (`oa:hasTarget`) de gebeurtenissen waarvoor het geldt. In deze selectie is dat alleen de participatieperiode.

```mermaid
classDiagram
    direction BT

    class vizier["conceptscheme:vizier"] {
        <<skos:ConceptScheme>>
        prefLabel = Conceptschema VIZIER
    }

    class grup["procedure:grup"] {
        <<p-plan:Plan>>
        prefLabel = GRUP-procedure
    }

    class stap_voorbereiding["stap:voorbereiding"] {
        <<p-plan:MultiStep>>
        prefLabel = Voorbereiding
        notation = 1
    }
    class stap_startnota["stap:startnota"] {
        <<p-plan:MultiStep>>
        prefLabel = Startnota
        notation = 2
    }

    class sub_nog_niet_opgestart["substap:nog-niet-opgestart"] {
        <<p-plan:MultiStep>>
        prefLabel = Nog niet opgestart
        notation = 1.1
    }
    class sub_verkenning["substap:verkenning"] {
        <<p-plan:MultiStep>>
        prefLabel = Verkenning
        notation = 1.2
    }
    class sub_opmaak_startnota["substap:opmaak-startnota-procesnota"] {
        <<p-plan:MultiStep>>
        prefLabel = Opmaak startnota en procesnota
        notation = 2.1
    }
    class sub_goedkeuring_startnota["substap:goedkeuring-startnota-participatieperiode"] {
        <<p-plan:MultiStep>>
        prefLabel = Goedkeuring startnota en participatieperiode
        notation = 2.2
    }

    class gb_agenderingsnota["gebeurtenis:agenderingsnota"] {
        <<p-plan:Step>>
        prefLabel = Agenderingsnota
    }
    class gb_voordrachtfiche["gebeurtenis:voordrachtfiche"] {
        <<p-plan:Step>>
        prefLabel = Voordrachtfiche
    }
    class gb_planteam["gebeurtenis:planteam"] {
        <<p-plan:Step>>
        prefLabel = Planteam
    }
    class gb_voorstel_startnota["gebeurtenis:voorstel-startnota-kabinet"] {
        <<p-plan:Step>>
        prefLabel = Voorstel van startnota naar kabinet, eerste keer
    }
    class gb_goedkeuring_startnota["gebeurtenis:goedkeuring-startnota"] {
        <<p-plan:Step>>
        prefLabel = Goedkeuring startnota
    }
    class gb_participatieperiode["gebeurtenis:participatieperiode"] {
        <<p-plan:Step>>
        prefLabel = Participatieperiode
    }
    class gb_participatiemoment["gebeurtenis:participatiemoment"] {
        <<p-plan:Step>>
        prefLabel = Participatiemoment
    }

    class annotatie_timing["annotatie:timing"] {
        <<oa:Annotation>>
        motivatedBy = oa:tagging
        bodyValue = timing
    }

    %% topconcept
    grup --> vizier : topConceptOf

    %% hiërarchie: p-plan:isStepOfPlan = skos:broader
    stap_voorbereiding --> grup : isStepOfPlan / broader
    stap_startnota --> grup : isStepOfPlan / broader

    sub_nog_niet_opgestart --> stap_voorbereiding : isStepOfPlan / broader
    sub_verkenning --> stap_voorbereiding : isStepOfPlan / broader
    sub_opmaak_startnota --> stap_startnota : isStepOfPlan / broader
    sub_goedkeuring_startnota --> stap_startnota : isStepOfPlan / broader

    gb_agenderingsnota --> sub_verkenning : isStepOfPlan / broader
    gb_voordrachtfiche --> sub_verkenning : isStepOfPlan / broader
    gb_planteam --> sub_verkenning : isStepOfPlan / broader
    gb_planteam --> sub_opmaak_startnota : isStepOfPlan / broader
    gb_voorstel_startnota --> sub_opmaak_startnota : isStepOfPlan / broader
    gb_goedkeuring_startnota --> sub_goedkeuring_startnota : isStepOfPlan / broader
    gb_participatieperiode --> sub_goedkeuring_startnota : isStepOfPlan / broader
    gb_participatiemoment --> sub_goedkeuring_startnota : isStepOfPlan / broader

    %% annotatie: oa:hasTarget
    annotatie_timing ..> gb_participatieperiode : hasTarget

    %% volgorde: p-plan:isPrecededBy
    stap_startnota ..> stap_voorbereiding : isPrecededBy
    sub_verkenning ..> sub_nog_niet_opgestart : isPrecededBy
    sub_goedkeuring_startnota ..> sub_opmaak_startnota : isPrecededBy
    gb_voordrachtfiche ..> gb_agenderingsnota : isPrecededBy
```

Het label van `gebeurtenis:voorstel-startnota-kabinet` is in `vizier.ttl` "Voorstel van startnota naar kabinet (eerste
keer)". In het diagram zijn de haakjes vervangen door een komma: Mermaid leest een veld met haakjes in een classDiagram
als een methode.
