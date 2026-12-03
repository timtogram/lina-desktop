# Lina Desktop & Mobile — Roadmap (Stand 03.12.2026)

Ziel: Lina (Hermes-Avatar-Stimme) als kleine Mac-App mit eigenem Fenster starten; später Zugriff von Handy mit vollständigem Video- und Ton-Streaming.

## Phase 1 — Mac-Desktop-App (kleines Fenster, schneller Start)

| Option | Aufwand | Anmerkung |
|---|---|---|
| A. Hermes Desktop nutzen | niedrig | Existiert bereits (Electron-basiert); kein eigener Bau, aber weniger Anpassungsspielraum. |
| B. Tauri-Shell um die bestehende Webrtc/voicechat-Oberfläche | mittel | Sehr kleines Binary (~10 MB), nutzt das `webrtc/`+`voicechat/` in diesem Repo als Frontend. Empfehlung. |
| C. Electron-Wrapper | mittel | Größer und schwerer, aber maximale Ökosystem-Kompatibilität. |
| D. pywebview (schlankes Python-Fenster) | niedrig–mittel | Passt gut zum Python-Backend (`run_local.py`), minimaler Umfang. |

Abzugrenzen vom Avatar selbst (MLX-Port liegt als `SPEC_MLX_PORT.md` vor) — hier geht es nur um die App-Hülle.

## Phase 2 — Mobile Zugriff (iPhone/Android)

- WebRTC via LiveKit (self-hosted) oder Daily/Cloudflare Realtime: Audio + Video-Track des Avatars, Mikrofon-Stream zurück.
- Browser-basiert (PWA) zuerst: kein App-Store, gleiche Oberfläche. Native App (Tauri 2 mobile / Capacitor) erst später.
- STUN/TURN (coturn) für NAT-Traversal; HTTPS erforderlich.

## Phase 3 — "Neu bauen wie ein eigener Charakter"

- Persönlichkeit/Prompt in Konfigurationsdatei (Name, Stimme, Stil) statt hartkodiert.
- Avatar-Video:Talking-Head-Rendering (z. B. die Flow-Transformer aus diesem Repo) als Video-Source im WebRTC-Track.
- Anpassbarkeit: Profile pro Gerät (Mac-Fenster vs. Handy).

## Nächste konkrete Schritte

1. Option B (Tauri) oder D (pywebview) als Spike in `desktop-app/` aufsetzen.
2. Webrtc-Server (`webrtc/`) hinter LiveKit migrieren bzw. LiveKit-Token-Flow ergänzen.
3. iOS-Safari-Test: Mikrofonfreigabe + Autoplay von Video/Audio.

Offene Entscheidungen: Option B vs. D, LiveKit self-hosted vs. Cloud, PWA vs. native.
