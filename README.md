# Ringrechner

Installierbare PWA zur Auswertung von Schießergebnissen (Serien, X/F, Verlauf).

## Lokal starten

Beliebigen lokalen Webserver im Projektordner starten, z. B.:

```bash
python3 -m http.server 8080
```

Dann im Browser: `http://localhost:8080`

> Hinweis: Service Worker und „Installieren“ funktionieren nur über **http://localhost** oder **https://** – nicht über `file://`.

## Als App installieren

### Android (Chrome)
1. Seite öffnen  
2. Menü → **App installieren** / **Zum Startbildschirm hinzufügen**

### iPhone (Safari)
1. Seite öffnen  
2. Teilen → **Zum Home-Bildschirm**

### Desktop (Chrome / Edge)
1. Seite öffnen  
2. Install-Symbol in der Adresszeile oder Menü → **App installieren**

## GitHub Pages

1. Repo anlegen und diesen Ordner pushen  
2. Settings → Pages → Branch `main` / Ordner `/` (oder `/docs`)  
3. Nach dem Deploy die HTTPS-URL öffnen und installieren  

## Dateien

| Datei | Bedeutung |
|--------|-----------|
| `index.html` | App (alles in einer Datei) |
| `manifest.webmanifest` | PWA-Manifest |
| `sw.js` | Service Worker (Offline) |
| `icons/` | App-Icons |

Daten (Serien, Verlauf, Einstellungen) liegen nur lokal im Browser (`localStorage`).
