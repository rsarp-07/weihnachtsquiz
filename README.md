# Weihnachtsquiz

Familien-Quiz im Pub-Quiz-Stil. Der Laptop zeigt das Spielbrett auf dem Fernseher, die Spieler antworten auf dem Handy.

- Laptop: Seite öffnen, unter „⚙ Spielleitung“ → „📱 Handys verbinden“ den QR-Code zeigen.
- Handys: QR-Code scannen, Figur wählen. Keine Anmeldung nötig.

Die Handys verbinden sich über PeerJS (WebRTC) direkt mit dem Laptop. Klappt die Direktverbindung nicht (z. B. in Gäste-WLANs), laufen die Nachrichten über den PeerJS-Vermittlungsserver. `peerjs.min.js` ist PeerJS 1.5.5 (MIT-Lizenz).
