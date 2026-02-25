# AndroidTV Dashboard

En Flutter-app för NVIDIA Shield TV. Ger snabb access till väder, smarta lampor, fotbollsmatcher, kameror och VPN-kontroll – allt på ett ställe på TV:n.

> Se detaljerad teknisk dokumentation i [androidtv_dashboard/README.md](androidtv_dashboard/README.md)

## Funktioner

- **Väder** – Aktuellt väder och 3-dagarsprognos för Västerås och Málaga
- **IKEA Dirigera** – Styr lampor per rum (av/på, alla av, alla på)
- **Fotbollsmatcher** – Nästa match + live-poäng för Arsenal och Västerås SK
- **Aqara-kameror** – Live RTSP-videoström direkt i appen
- **NordVPN** – Visa VPN-status och pausa i 30 min / 1 tim / 2 tim
- **Snabblänkar** – Netflix, YouTube, Kodi, Plex, SVT Play

## Teknik

- Flutter (Dart) – kompileras till Android APK
- OpenWeatherMap API – väder
- API-Football – matchdata
- IKEA Dirigera REST API – lampstyrning
- Aqara RTSP – kameraströmmar
- Installeras på Shield via ADB
