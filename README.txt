FOODLENS PWA — STARTER

Was enthalten ist:
- Mobile-first FoodLens Website
- Fotoauswahl und Kamera-Upload
- Vorschau des ausgewählten Bildes
- Demo-Analyse-Ansicht (noch KEINE echte KI-Erkennung)
- einfaches Food Journal (nur im aktuellen Browser-Tab/Sitzung)
- PWA-Manifest, App-Icon und Service Worker

WICHTIG:
Diese Version ist ein Frontend-Prototyp. Sie erkennt Essen noch nicht mit echter KI und berechnet keine echten Nährwerte. Dafür braucht es einen sicheren Backend-Endpunkt und einen KI-/Nährwertdaten-Anbieter. API-Schlüssel niemals in app.js oder im Browser hinterlegen.

KOSTENLOS VERÖFFENTLICHEN:
1. ZIP entpacken.
2. Projekt auf GitHub hochladen.
3. Bei einem statischen Hosting-Anbieter wie GitHub Pages ein kostenloses Projekt-Hosting aktivieren.
4. Die veröffentlichte HTTPS-Adresse auf dem iPhone in Safari öffnen.
5. Teilen -> Zum Home-Bildschirm.

Hinweis: Für PWA-Installation und Service Worker wird HTTPS benötigt (localhost zum Testen ausgenommen). iPhone-PWA-Verhalten hängt von iOS-Version und Browser ab.

Nächster technischer Schritt für echte KI:
- Frontend sendet das Bild an einen eigenen Backend-Endpunkt.
- Backend ruft den ausgewählten Vision-KI-Dienst auf.
- Backend liefert erkannte Lebensmittel, Unsicherheiten und Nährwertdaten zurück.
- Nutzer kann Zutaten und Portionsannahmen vor dem Speichern korrigieren.
