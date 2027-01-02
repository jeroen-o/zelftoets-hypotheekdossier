# Zelftoets hypotheekdossier

Site waarmee een hypotheekadviseur zijn eigen adviesdossier naloopt. toetskader van Project Zelftoets versie 1.1,
peildatum 30 december 2026, geldig tot 31 december 2027.

Live: https://jeroen-o.github.io/zelftoets-hypotheekdossier/

## Pagina's

| Bestand | Inhoud |
|---|---|
| `index.html` | home: wat de site doet en waar je begint |
| `handtoets.html` | A. handmatige toets: 86 toetspunten en de rekencontrole |
| `ai-toets.html` | B. systeemprompt en toetskader voor je eigen AI-omgeving: is het dossier compleet? |
| `adviestoets.html` | C. adviestoets-prompt: klopt het advies met dossier en bronnen? |
| `leidraad.html` | volledige tekst van de AFM-Leidraad Hypotheekadvisering (april 2026), met paginamarkering |
| `leidraad-hypotheekadvisering-2026.pdf` | de originele PDF van de AFM |
| `vragen-afm.html` | vier open punten in de leidraad, als vraag aan de AFM |
| `urenraming.html` | urenraming van een volledig adviestraject |
| `ai-afm.html` | het AFM-rapport over AI (december 2026), vertaald naar hypotheekadvies |
| `verantwoorde-hypotheek.html` | vragenlijst voor de klant: woonverleden, inkomen, pensioen en risico's |
| `handleiding.html` | handleiding voor de adviseur |

## Gedeelde bestanden

| Bestand | Inhoud |
|---|---|
| `stijl.css` | opmaak in eigen stijl |
| `kader.js` | toetskader, beide prompts en de normtabellen 2027; gebruikt door de drie toetspagina's |
| `toetskader.json` | dezelfde toetspunten als leesbaar bestand |
| `systeemprompt.md`, `adviestoets-prompt.md` | de prompts als losse tekst |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `deelbeeld.png` | logo, pictogram en afbeelding bij delen |

Geen build-stap, geen externe scripts of lettertypen, geen opslag. De pagina's werken ook vanaf schijf.

## De regels van de toets

- **Citaatplicht:** een punt telt alleen als aangetroffen met een letterlijk citaat uit het dossier.
- **Geen cijfer:** per onderdeel een telling en een werklijst.
- **Niets bewaren:** de site slaat niets op en verstuurt niets.
- **Geen oordeel:** niet over passendheid van het advies en niet over naleving van wet- of regelgeving.

## Status van de inhoud

- Deel A: 50 toetspunten bij de leidraad; 47 met letterlijk citaat en paginanummer, 1 op strekking
  (`os-07`, bron niet gecontroleerd) en 2 eigen aanvullingen (`le-07`, `os-06`).
- Deel B: 36 toetspunten uit Wft, BGfo, Trhk, Wet IB 2001 en NHG Voorwaarden en normen 2027-1, elk met
  letterlijk citaat. Een selectie, geen volledige wetstoets.
- Rekencontrole: financieringslastpercentages 2027 uit Staatscourant 2026, 38415. Geen vrijstellingen,
  gemengde leningen of eerdere jaren.
- De leidraadtekst is uit de PDF omgezet en woord voor woord met de PDF vergeleken. © AFM 2026; de PDF is leidend.
- De prompts zijn tussen 30 december 2026 en 1 januari 2027 getest op één fictief dossier met één AI-model.
- De adviestoets raadpleegt vijf bronnen, waaronder uitspraken van Kifid.
- De vertaling van het AFM-rapport over AI naar hypotheekadvies is een lezing van Project Zelftoets, geen norm van de AFM.
