# Karaoke Join

Mit Karaoke Join können Gäste am Handy Songs für eine laufende Karaoke-Runde wünschen und die aktuelle Warteschlange sehen. Die Oberfläche ist auf Deutsch und Englisch verfügbar.

## Einen Song wünschen

1. Scanne den QR-Code auf der Bühne, um die aktuelle Sitzung zu öffnen.
2. Gib deinen Namen ein und suche nach einem Songtitel oder Interpreten.
3. Tippe beim gewünschten Treffer auf **Hinzufügen**.

Die Live-Warteschlange zeigt den aktuellen Song, die nächsten Songs und die Namen der Gäste, die sie gewünscht haben. Songwünsche sind verfügbar, sobald der Host Karaoke am PC geöffnet und Spotify verbunden hat. Wenn die Sitzung abgelaufen ist, scanne den aktuellen QR-Code auf der Bühne.

## Lokal starten

Starte im Repository einen statischen Webserver. Mit Python 3 geht das so:

```sh
python3 -m http.server 8000
```

Öffne anschließend <http://localhost:8000>. Ohne Sitzung zeigt die Seite den Hinweis auf den QR-Code. Für die Songsuche, Songwünsche und die Live-Warteschlange brauchst du eine gültige Sitzung mit erreichbarem Karaoke-Backend.

## Hosting und Anbindung

Das Frontend besteht aus HTML, CSS und JavaScript und wird ohne Build-Schritt auf GitHub Pages ausgeliefert. Der Einladungslink übergibt die Adresse der Sitzung im URL-Fragment. Die Seite kann auch direkt unter dem Sitzungspfad `/join/<sitzung>/` bereitgestellt werden.

Die Songsuche und Songwünsche laufen per `POST` über `api` relativ zur Sitzung. Die Warteschlange wird per `GET` über `queue` geladen und regelmäßig aktualisiert, solange die Seite sichtbar ist. Das Backend wird vom Karaoke-Host bereitgestellt.

[Karaoke Join auf GitHub Pages](https://david-x3d.github.io/karaoke-join/)
