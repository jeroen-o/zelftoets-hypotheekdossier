# Zelftoets hypotheekdossier

Werklijst waarmee een hypotheekadviseur zijn eigen adviesdossier naloopt. NVHP-toetskader versie 0.9.

- **Deel A — leidraad:** 50 toetspunten bij de herziene AFM-Leidraad Hypotheekadvisering (april 2026),
  in de hoofdstukindeling van de leidraad zelf.
- **Deel B — wet- en regelgeving en NHG:** 36 toetspunten uit de Wft, het BGfo, de Tijdelijke regeling
  hypothecair krediet (Trhk), de Wet inkomstenbelasting 2001 (eigenwoningregeling) en de Voorwaarden
  en normen 2027-1 van NHG.
- **Rekencontrole:** maandlast annuïtair en lineair, maandlast bij 2 en 3 procentpunt hogere rente,
  lening ten opzichte van woningwaarde, financieringslast volgens Trhk art. 3 lid 2 met het
  financieringslastpercentage voor 2027, en terugverdientijd bij oversluiten.

De NVHP levert **de toets, niet de toetsdienst**. Er wordt niets geüpload en de NVHP ziet geen
klantgegevens.

## Bestanden

| Bestand | Wat het is |
|---|---|
| `index.html` | losse pagina met toetspunten, citaatveld per punt en rekencontrole; één bestand, geen build-stap, geen externe bronnen, geen opslag |
| `systeemprompt.md` | de prompt om dezelfde toets in een eigen AI-omgeving te draaien; het toetskader kopieer je met de knop "Kopieer toetskader" op de pagina |

| `adviestoets-prompt.md` | tweede prompt: legt het gegeven advies naast het dossier en naast finrecht.nl, acception.nl, nvhp-syllabus.nl en hypothecairplanner.nl; vraagt een AI-omgeving met webtoegang |

| `handleiding.html` | handleiding voor de adviseur: met de hand, met AI, rekencontrole, grenzen |
| `toetskader.json` | alle toetspunten met bron, citaat en vindplaats; dezelfde gegevens als in de pagina |

## De drie regels

- **Citaatplicht.** Een punt telt alleen als aangetroffen met een letterlijk citaat uit het dossier.
- **Geen cijfer.** Per onderdeel een telling, geen score.
- **Niets bewaren.** De pagina gebruikt geen `localStorage` en geen server; alles verdwijnt bij vernieuwen.
  De uitkomst is een werklijst, geen dossierstuk.

## Status van de inhoud

Bij elk toetspunt staat de bron: een letterlijk citaat uit de leidraad met paginanummer, een
letterlijk citaat uit een wetsartikel, of de vermelding dat het een NVHP-aanvulling is.

- **Leidraad:** 47 van de 50 punten dragen een citaat. Die zijn op 30 december 2026 woord voor woord
  gecontroleerd tegen de tekst van de leidraad. Twee punten zijn NVHP-aanvullingen; één punt (`os-07`)
  komt niet uit deze leidraad en is niet gecontroleerd.
- **Wet- en regelgeving:** alle wetscitaten zijn op 30 december 2026 woord voor woord gecontroleerd
  tegen de teksten uit de wettenbank: Wft (geldend vanaf 29 september 2026), BGfo (vanaf 30 oktober
  2026), Trhk (vanaf 1 januari 2026) en Wet IB 2001 (vanaf 21 februari 2026). Versies voor 2027 van
  de Trhk en de Wet IB stonden er op dat moment nog niet in.
- **NHG:** de negen citaten zijn op dezelfde dag gecontroleerd tegen de Voorwaarden en normen 2027-1
  van nhg.nl, met paginanummer.

Of de vraag bij een punt de bron juist weergeeft, blijft een oordeel van de redactie.

## Wat deze toets niet is

- Geen oordeel over naleving van wet- of regelgeving en geen oordeel of een advies passend is.
- Geen volledige wetstoets: deel B is een selectie. Niet opgenomen zijn onder meer
  de regels voor het aanbod van de geldverstrekker,
  privacy- en witwasregels en de voorwaarden van afzonderlijke geldverstrekkers. Van de fiscale
  wetgeving is alleen de eigenwoningregeling opgenomen; dit vervangt geen fiscaal advies.
- Geen volledige leentoets: de rekencontrole kent de tabellen met financieringslastpercentages voor
  2027 (Staatscourant 2026, 38415, rij voor rij vergeleken met de bijlage van het Nibud), maar
  verwerkt geen vrijstellingen, gemengde leningen of eerdere jaren.
- De Trhk en de NHG-normen richten zich tot de aanbieder van het krediet, niet tot de adviseur.
- De leidraad beschrijft elementen uit een goede adviespraktijk en is geen uitputtende norm.
