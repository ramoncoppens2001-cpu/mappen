# Mappenstructuur

Statische tool (één bestand: `index.html`) die dossiermappen aanmaakt op de schijf
(straks de T-schijf) voor taxatieopdrachten, met de standaard submappen uit een sjabloonmap.
Huisstijl: Savills (navy `#25273A`, geel `#FFDF00`, crème `#EEE8E3`).

## Bestanden
- `index.html` — de hele app: CSS, HTML en JS in één bestand. Geen build-stap, geen libraries.
- `voorbeelden/` — de echte sjabloonstructuur (`enkel object`, `portefeuille` met `Dossiernummer`)
  en `voorbeeld applicatie.html` (een andere tool, alleen als stijlvoorbeeld). Niet aanpassen.
- `test-schijf/` — speelmap om als werkmap te kiezen tijdens het testen (staat in .gitignore).
  Bevat `01. Dossier voorbeeld` (kopie van `voorbeelden/`) zoals op de echte schijf. Zet bij
  lokaal testen in Instellingen › Paden het pad op de test-schijf, anders blokkeert de naamcontrole.

## Hoe het werkt
- **File System Access API** (`showDirectoryPicker`): alleen Edge/Chrome. Andere browsers
  krijgen alleen de controle + het PowerShell-script.
- Standaardpaden in `STANDAARD_PADEN`: werkmap `T:\Dossiers\2026`, sjabloon
  `T:\Dossiers\2026\01. Dossier voorbeeld`. Aan te passen in Instellingen › Paden aanpassen
  (de sjabloonmap schuift mee met de werkmap, `zetPad()`).
- Alleen de **werkmap** wordt gekozen (readwrite, bevat de opdrachtgevers). De **sjabloonmap**
  (`enkel object` en `portefeuille` → daarin `Dossiernummer`, regex `RE_OBJECT` e.d.) wordt in de
  werkmap gezocht (`sjabloonUitWerkmap()`, `bron: 'werkmap'`): geen aparte toestemming nodig.
  Alleen als hij daar niet staat, kies je hem apart (`bron: 'eigen'`, eigen handle in IndexedDB).
  De sjabloonmap telt niet mee als opdrachtgever (`klantNamen()`) en mag geen klantnaam zijn.
- Handles worden onthouden in **IndexedDB** (`mappenstructuur` / store `mappen`); paden en de
  gekozen invulwijze in **localStorage** (`mappenstructuur.instellingen`). `herstelKoppelingen()`
  verbindt bij het openen vanzelf als de toestemming er nog is. Zo niet (na een herstart): balk
  met **Verbinden** (`verbindAlles()`), en die toestemming wordt ook bij de eerste klik op de pagina
  gevraagd. Nog nooit gekoppeld → het instellingenvenster opent vanzelf als welkomstscherm.
- Instellingen (werkmap, sjabloon, paden, PowerShell) zitten achter de knop rechtsboven
  (`dlgSchijf`, `openInstellingen()`).
- Structuur op schijf:
  - los object: `werkmap\Opdrachtgever\12345\<inhoud enkel object>`
  - portefeuille: `werkmap\Opdrachtgever\Portefeuille\<inhoud portefeuille>` + per nummer
    `\12345\<inhoud Dossiernummer>`
- Dossiernummers zijn altijd precies 5 cijfers. Max. 500 per keer (`MAX_NUMMERS`).

## Fool proof
- **Mappen aanmaken** is geblokkeerd als: niet verbonden, de gekozen werkmap een andere naam heeft
  dan het pad in de instellingen (`padWaarschuwing()`), of het sjabloon niet compleet is
  (`sjabloonProbleem()`). Ook `maakAan()` zelf controleert dit.
- Nieuwe opdrachtgever: vinkje verplicht (`moetKlantBevestigen()`, `staat.bevestigdeKlant`),
  plus "Bedoel je misschien…" bij lijkende namen (`lijktOp()`: zonder B.V./N.V., leestekens,
  begint-met of 1–2 letters verschil). Ook bij een nieuwe portefeuille (zonder vinkje).
- Rechts staat de **Controle** (`tekenControle()`): het pad per niveau met Nieuw/Bestaat al, en een
  uitklapbaar lijstje submappen uit het sjabloon (`tekenSubmappen()`).

## Flow in de code
`vernieuw()` (debounced) → `vernieuwNu()`:
`leesFormulier()` → `bouwPlan()` (boom van knopen) → `controleerBestaan()` (zet `status`:
`nieuw` / `bestaat` / `conflict` / `invullen` / `gepland` / `onbekend`) → `telPlan()` →
alle `teken…()`-functies. `staat.generatie` voorkomt dat een oudere, tragere controle een
nieuwere overschrijft.

`maakAan()` controleert vlak voor het schrijven nog één keer vers, maakt alleen knopen met
status `nieuw`, en **overschrijft nooit** (`bestaatAl()`). Een log maakt **Ongedaan maken**
mogelijk: alleen wat net gemaakt is, alleen lege mappen en ongewijzigde bestanden.

`psTekst()` maakt een PowerShell-script dat hetzelfde doet. Strings worden gequote met `q()`
(enkele quotes, `'` verdubbeld). Download als `.ps1` met BOM en CRLF.

## Afspraken voor deze code
- Namen van variabelen, functies, CSS-klassen en ids in het **Nederlands**.
- Kleuren en maten als CSS-variabelen in `:root`.
- Alle tekst die in `innerHTML` gaat via `esc()`. Mapnamen komen van de schijf en zijn
  niet te vertrouwen.
- Nooit iets naar een server sturen. Geen externe scripts of fonts: de pagina moet offline werken.
- Mapnamen controleren met `controleerNaam()` (verboden Windows-tekens, gereserveerde namen,
  eindigt op punt, max. 100 tekens). Waarschuwing bij paden > 240 tekens (`PAD_LIMIET`).
- Breakpoints: 1099px (één kolom, controle onder het formulier), 699px (mobiel), 400px.
  Altijd testen op **375** en **1280 px**.

## Testen
- Serveer lokaal (bijv. `python -m http.server 8765 --bind 127.0.0.1`) en open
  `http://127.0.0.1:8765/`. Via `file://` werkt de map-API minder betrouwbaar.
- Een echte map kiezen kan niet automatisch (native dialoog). Voor automatische tests:
  vul het **Origin Private File System** (`navigator.storage.getDirectory()`) met een
  test-structuur en roep `window.mappenstructuur.koppel('werkmap' | 'sjabloon', handle)` aan.
  Maak in het OPFS een map `2026` met daarin `01. Dossier voorbeeld`, dan klopt de naamcontrole.
- `window.mappenstructuur` geeft toegang tot `staat`, `koppel`, `vernieuwNu`, `verversAlles`,
  `openInstellingen`, `psTekst`, `leesNummers`, `instellingen` en `lijstCache`.
