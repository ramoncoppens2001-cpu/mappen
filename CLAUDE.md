# Mappenstructuur

Statische tool (één bestand: `index.html`) die dossiermappen aanmaakt op de schijf
(straks de T-schijf) voor taxatieopdrachten, met de standaard submappen uit een sjabloonmap.
Huisstijl: Savills (navy `#25273A`, geel `#FFDF00`, crème `#EEE8E3`).

## Bestanden
- `index.html` — de hele app: CSS, HTML en JS in één bestand. Geen build-stap, geen libraries.
- `voorbeelden/` — de echte sjabloonstructuur (`enkel object`, `portefeuille` met `Dossiernummer`)
  en `voorbeeld applicatie.html` (een andere tool, alleen als stijlvoorbeeld). Niet aanpassen.
- `test-schijf/` — speelmap voor lokaal testen (staat in .gitignore). Kies `test-schijf\Dossiers`
  als hoofdmap: daarin `2026` (met `.voorbeelden`, kopie van `voorbeelden/`) en `2025`.

## Hoe het werkt
- **File System Access API** (`showDirectoryPicker`): alleen Edge/Chrome. Andere browsers
  krijgen alleen de controle + het PowerShell-script.
- Opbouw van de schijf: **hoofdmap** `T:\Dossiers` → map per **jaar** (`2026`, `2027`, …) → daarin
  de opdrachtgevers én de voorbeeldenmap `.voorbeelden` (`enkel object` en `portefeuille` → daarin
  `Dossiernummer`, regex `RE_OBJECT` e.d.). Standaarden in `STANDAARD`, aan te passen in
  Instellingen › Paden aanpassen. `basisPad('hoofdmap' | 'werkmap' | 'sjabloon')` geeft de paden.
- Alleen de **hoofdmap** wordt één keer gekozen (readwrite, `kiesMap()`). `openJaar()` opent
  `hoofdmap\<staat.jaar>` als `staat.werkmap` en zoekt daarin de voorbeeldenmap (`zoekSjabloon()`,
  ook verborgen mappen; vangnet: naam met voorbeeld/sjabloon). Geen extra toestemming nodig.
- `staat.jaar` = standaard `HUIDIG_JAAR`. In Instellingen kan tijdelijk een ander jaar
  (`kiesJaar()`); dat wordt bewust **niet** onthouden. Bij een ander jaar: oranje balk + label in
  de controle. Bestaat de map van het jaar niet → blokkeren, niets zelf aanmaken.
- `.voorbeelden` begint met een punt en valt daardoor onder `verborgen()`: telt niet als
  opdrachtgever. `klantNamen()` sluit de voorbeeldenmap sowieso uit, en die naam mag geen klantnaam zijn.
- Ongedaan maken gebruikt de map van de run zelf (`staat.laatsteRun.map`), ook na een jaarwissel.
- De handle wordt onthouden in **IndexedDB** (`mappenstructuur` / store `mappen`, sleutel
  `hoofdmap`); paden en de gekozen invulwijze in **localStorage** (`mappenstructuur.instellingen`). `herstelKoppelingen()`
  verbindt bij het openen vanzelf als de toestemming er nog is. Zo niet (na een herstart): balk
  met **Verbinden** (`verbindAlles()`), en die toestemming wordt ook bij de eerste klik op de pagina
  gevraagd. Nog nooit gekoppeld → het instellingenvenster opent vanzelf als welkomstscherm.
- Instellingen (hoofdmap, jaar, paden, PowerShell) zitten achter de knop rechtsboven
  (`dlgSchijf`, `openInstellingen()`). Op mobiel toont die knop alleen het jaar.
- Structuur op schijf:
  - los object: `werkmap\Opdrachtgever\12345\<inhoud enkel object>`
  - portefeuille: `werkmap\Opdrachtgever\Portefeuille\<inhoud portefeuille>` + per nummer
    `\12345\<inhoud Dossiernummer>`
- Dossiernummers zijn altijd precies 5 cijfers. Max. 500 per keer (`MAX_NUMMERS`).

## Fool proof
- **Mappen aanmaken** is geblokkeerd zolang `schijfProbleem()` iets meldt: niet verbonden, de
  gekozen hoofdmap heeft een andere naam dan het pad in de instellingen of is zelf een jaarmap
  (`padWaarschuwing()`), de map van het jaar ontbreekt, of de voorbeelden zijn niet compleet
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
  test-structuur en roep `window.mappenstructuur.koppel('hoofdmap', handle)` aan.
  Maak in het OPFS een map `Dossiers` met daarin `<jaar>\.voorbeelden\…`, dan klopt de naamcontrole.
- `window.mappenstructuur` geeft toegang tot `staat`, `koppel`, `kiesJaar`, `vernieuwNu`,
  `verversAlles`, `openInstellingen`, `psTekst`, `leesNummers`, `instellingen` en `lijstCache`.
