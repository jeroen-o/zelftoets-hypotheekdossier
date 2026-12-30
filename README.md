# Zelftoets hypotheekdossier

Werklijst waarmee een hypotheekadviseur zijn eigen adviesdossier naloopt langs 50 toetspunten
bij de herziene AFM-Leidraad Hypotheekadvisering, in de hoofdstukindeling van de leidraad zelf.
NVHP-toetskader versie 0.2.

De NVHP levert **de toets, niet de toetsdienst**. Er wordt niets geüpload en de NVHP ziet geen
klantgegevens.

## Bestanden

| Bestand | Wat het is |
|---|---|
| `index.html` | losse pagina met de 50 toetspunten en een citaatveld per punt; één bestand, geen build-stap, geen opslag |
| `systeemprompt.md` | de prompt om dezelfde toets in een eigen AI-omgeving te draaien |

## De drie regels

- **Citaatplicht.** Een punt telt alleen als aangetroffen met een letterlijk citaat uit het dossier.
- **Geen cijfer.** Per onderdeel een telling, geen score.
- **Niets bewaren.** De pagina gebruikt geen `localStorage` en geen server; alles verdwijnt bij vernieuwen.
  De uitkomst is een werklijst, geen dossierstuk.

## Status van de inhoud

Bij elk toetspunt staat of het steunt op een letterlijk citaat uit de leidraad, op de strekking
ervan, of een NVHP-aanvulling is die niet in de leidraad voorkomt.

**Let op:** de citaten uit de leidraad zijn nog niet door de redactie naast het origineel gelegd.
De leidraad beschrijft elementen uit een goede adviespraktijk en is geen uitputtende norm; alles
afvinken is geen garantie dat een advies passend is. Deze toets is geen advies en geen oordeel
over naleving van wet- of regelgeving.

`systeemprompt.md` verwijst naar `toetskader/leidraad-2026.yaml` en `cijfers/<jaar>.json`; die
bestanden staan niet in deze repository.
