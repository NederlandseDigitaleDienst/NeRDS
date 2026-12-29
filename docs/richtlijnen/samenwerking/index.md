---
title: "8. Deel, hergebruik en werk samen"
summary: Vermijd dubbel werk en onnodige kosten door samen te werken binnen de overheid en door technologie te delen en te hergebruiken.
icon: handshake
relations:
  - open-source
  - integratie
  - duurzaamheid
---

# 8. Deel, hergebruik en werk samen

Door samen te werken, kennis te delen en oplossingen te hergebruiken, kunnen overheidsorganisaties efficiënter werken, kosten besparen en betere diensten leveren aan burgers en bedrijven.

## Waarom is het belangrijk?

- **Interoperabiliteit:** Systemen kunnen gemakkelijk gegevens uitwisselen en samenwerken
- **Kosteneffectiviteit**: Voorkom dat het wiel meerdere keren wordt uitgevonden
- **Hogere kwaliteit**: Profiteer van bestaande, bewezen oplossingen
- **Snellere implementatie**: Versnel projecten door bestaande componenten te gebruiken
- **Kennisdeling**: Leer van ervaringen en expertise van anderen
- **Standaardisatie**: Bevorder consistentie en interoperabiliteit
- **Innovatie**: Combineer inzichten en benaderingen voor nieuwe oplossingen

Door actief samen te werken, kennis te delen en bestaande oplossingen te hergebruiken, kan de overheid efficiënter werken, kosten besparen en consistentere diensten leveren aan burgers en bedrijven.

## Hoe pas je het toe?

<div class="direct-aan-de-slag">
    <h3>Direct aan de slag</h3>

    <div class="warning-banner">
        <strong>In ontwikkeling:</strong> De onderstaande functionaliteit is nog in ontwikkeling.
    </div>

    <div class="action-cards" data-richtlijn="samenwerking"></div>
</div>

## Werk over organisatiegrenzen heen

Inwoners en ondernemers zien één overheid, geen losse organisaties. Toch bouwt elke organisatie vaak haar eigen portaal, met haar eigen deel van de gegevens. Begin daarom bij de vraag van de gebruiker en zoek uit welke organisaties samen het antwoord hebben.

Een voorbeeld is [Vorderingenoverzicht Rijk](https://developer.overheid.nl/blog/2025/04/17/interview-vorijk){:target="_blank"}. Daarmee zien burgers in één app hun openstaande betalingen bij verschillende overheidsorganisaties. De app haalt de gegevens rechtstreeks bij de bron op en slaat ze nergens anders op. Organisaties kunnen de losse open source componenten hergebruiken of er zelf een bouwen volgens dezelfde standaard.

??? expander "Praktische tips"
    - **Breng de hele keten in kaart** - Welke organisaties komt de gebruiker tegen voor deze vraag, en wie heeft welke gegevens?
    - **Betrek andere organisaties vanaf het begin** - Maak samen afspraken over doel, rollen, beheer en kosten, voordat het ontwerp vastligt.
    - **Ontsluit gegevens met API's** - Dan kunnen ook andere organisaties er diensten op bouwen. Zie [Gebruik open standaarden](../open-standaarden/index.md) en [Maak beter gebruik van data](../data/index.md).
    - **Kijk eerst of een nieuw portaal nodig is** - Misschien past de dienst in een voorziening die gebruikers al kennen.

## Werk in korte stappen en laat het zien

Wie pas aan het eind laat zien wat er is gemaakt, hoort ook pas aan het eind wat er niet klopt. Werk daarom in korte stappen: maak iets kleins, laat het zien, leer ervan en stuur bij. Zo merk je ook eerder dat een project dreigt vast te lopen.

??? expander "Praktische tips"
    - **Geef regelmatig een demo** - Nodig ook gebruikers, bestuurders en andere organisaties uit. Laat werkende onderdelen zien, geen plannen.
    - **Vertel ook hoe het gaat** - Bespreek wat tegenzit en wat je hebt geleerd, niet alleen het resultaat.
    - **Test elke stap met gebruikers** - Zie [Stel gebruikersbehoeften vast](../gebruikersbehoeften/index.md).
    - **Houd ruimte om bij te sturen** - Leg in planning, opdracht en contract het doel vast en niet elke functie. Zie [Definieer je inkoopstrategie](../inkoop/index.md).

## Leer van wat misgaat

In elk systeem gaat vroeg of laat iets mis: een storing van een dag, een datalek, een algoritme dat burgers verkeerd indeelt, een release die teruggedraaid moet worden. Open samenwerken betekent ook dat je daar open over bent, tegen collega's, andere overheden en de mensen die je dienst gebruiken. Een team dat fouten durft te melden, hoort problemen eerder. Een organisatie die uitlegt wat er misging en wat ze eraan doet, houdt het vertrouwen van burgers langer vast dan een die zwijgt.

Dat lukt alleen als niemand bang hoeft te zijn. Een evaluatie zonder schuldvraag (in het Engels een *blameless post-mortem*) gaat ervan uit dat iedereen handelde naar wat diegene op dat moment wist en kon. De vraag is hoe het systeem, het proces of de organisatie de fout mogelijk maakte. Daar vind je oorzaken die je kunt wegnemen, en die andere teams ook hebben.

??? expander "Praktische tips"
    - **Evalueer meer dan beveiligingsincidenten** - Ook een storing, een fout in een besluit, een klacht over toegankelijkheid, een project dat vastliep of een bijna-incident verdient een evaluatie.
    - **Communiceer al tijdens het incident** - Houd een statuspagina of kanaal bij, zodat gebruikers en afhankelijke teams weten wat er speelt en niet zelf gaan raden.
    - **Leg eerst de tijdlijn vast** - Schrijf binnen een paar dagen op wat er gebeurde en wanneer, zolang iedereen het nog weet.
    - **Behandel "menselijke fout" als begin van het onderzoek** - Vraag door: waarom lag die handeling zo voor de hand, en wat had het tegengehouden?
    - **Laat leidinggevenden het goede voorbeeld geven** - Wie zelf een fout openlijk bespreekt, maakt het voor het team veilig om hetzelfde te doen.
    - **Geef elke verbeteractie een eigenaar en een datum** - Kijk later na of de actie is uitgevoerd.
    - **Publiceer de evaluatie** - Eerst binnen je organisatie, en waar het kan openbaar, zodat andere overheden er ook van leren. Een bekend voorbeeld is de [openbare evaluatie van GitLab na het verlies van een productiedatabase](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/){:target="_blank"}.
    - **Een evaluatie vervangt geen melding** - Een datalek meld je binnen 72 uur na ontdekking bij de [Autoriteit Persoonsgegevens](https://www.autoriteitpersoonsgegevens.nl/themas/beveiliging/datalekken){:target="_blank"}, ook als de evaluatie nog loopt.

## Gerelateerde hulpmiddelen

### Naslagwerk

- [Government Design Principles](https://www.gov.uk/guidance/government-design-principles){: lang="en" } - Ontwerpprincipes van de Britse overheid, met "Iterate. Then iterate again" over werken in korte stappen
- [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/){: lang="en" } - Hoofdstuk uit het Google SRE Book over evalueren zonder schuldvraag

### Communities

- [Common Ground](https://developer.overheid.nl/communities/common-ground){:target="_blank"} - Gemeenten werken samen aan herbruikbare softwarecomponenten en standaarden
- [Developer Overheid](https://developer.overheid.nl/){:target="_blank"} - Platform voor kennisdeling en samenwerking tussen overheidsontwikkelaars

## Gerelateerde richtlijnen

- [3. Werk transparant en gebruik open source](../open-source/index.md)
- [9. Integreer technologie](../integratie/index.md)
- [13. Maak je technologie duurzaam](../duurzaamheid/index.md)
