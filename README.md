# Recly – Updates

Dieses Repository enthält nur die Update-Pakete für **Recly Hub** (Recly Recorder und Recly Studio), keinen Quellcode.

Der Hub lädt automatisch `releases.json` aus dem neuesten Release. Er prüft die Ed25519-Signatur (`releases.json.sig`) sowie Größe und SHA-256 jedes Pakets. Nicht signierte oder veränderte Pakete werden nicht installiert.
