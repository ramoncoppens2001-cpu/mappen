# Mappenstructuur

Statische tool (`index.html`) die dossiermappen aanmaakt voor taxatieopdrachten,
met de standaard submappen uit een sjabloonmap.

- Werkt in Edge en Chrome (File System Access API). Andere browsers krijgen een PowerShell-script.
- Alles draait in de browser: er wordt niets naar een server gestuurd en de pagina werkt offline.
- Geen build-stap: open `index.html` of zet de map op Netlify.

Lokaal testen:

```
python -m http.server 8765 --bind 127.0.0.1
```

en open `http://127.0.0.1:8765/`.
