# Mappenstructuur

Statische tool (één bestand: `index.html`) die dossiermappen aanmaakt op de schijf
(straks de T-schijf) voor taxatieopdrachten, met de standaard submappen uit een sjabloonmap.
Huisstijl: Savills (navy `#25273A`, geel `#FFDF00`, crème `#EEE8E3`).

## Bestanden
- `index.html` — de hele app: CSS, HTML en JS in één bestand. Geen build-stap, geen libraries.
- `voorbeelden/` — de echte sjabloonstructuur (`enkel object`, `portefeuille` met `Dossiernummer`)
  en `voorbeeld applicatie.html` (een andere tool, alleen als stijlvoorbeeld). Niet aanpassen.
- `test-schijf/` — speelmap om als werkmap te kiezen tijdens het testen.

## Hoe het werkt
- **File System Access API** (`showDirectoryPicker`): alleen Edge/Chrome. Andere browsers
  krijgen alleen het voorbeeld + het PowerShell-script.
- Twee mappen kiezen: **werkmap** (readwrite, bevat de opdrachtgevers) en **sjabloonmap**
  (read, bevat `enkel object` en `portefeuille` → daarin `Dossiernummer`). Herkenning gaat op
  naam met regex, zie `leesSjabloon()`.
- Handles worden onthouden in **IndexedDB** (`mappenstructuur` / store `mappen`); paden en de
  gekozen invulwijze in **localStorage** (`mappenstructuur.instellingen`). Na een herstart vraagt
  Chrome opnieuw toestemming → `verbindAlles()`.
- Structuur op schijf:
  - los object: `werkmap\Opdrachtgever\12345\<inhoud enkel object>`
  - portefeuille: `werkmap\Opdrachtgever\Portefeuille\<inhoud portefeuille>` + per nummer
    `\12345\<inhoud Dossiernummer>`
- Dossiernummers zijn altijd precies 5 cijfers. Max. 500 per keer (`MAX_NUMMERS`).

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
- Breakpoints: 1099px (één kolom), 860px (typekolom weg), 699px (mobiel, boom weg), 400px.
  Altijd testen op **375** en **1280 px**.

## Testen
- Serveer lokaal (bijv. `python -m http.server 8765 --bind 127.0.0.1`) en open
  `http://127.0.0.1:8765/`. Via `file://` werkt de map-API minder betrouwbaar.
- Een echte map kiezen kan niet automatisch (native dialoog). Voor automatische tests:
  vul het **Origin Private File System** (`navigator.storage.getDirectory()`) met een
  test-structuur en roep `window.mappenstructuur.koppel('werkmap' | 'sjabloon', handle)` aan.
- `window.mappenstructuur` geeft toegang tot `staat`, `vernieuwNu`, `psTekst`, `leesNummers`,
  `instellingen` en `lijstCache`.
