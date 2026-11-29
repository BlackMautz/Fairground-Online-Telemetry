# Changelog – Fairground Online Telemetry & Web-Fahrpult

## v1.1.4 (2026-11-29)

### Hotfix
- **Kein ungewolltes Licht-Aus am Mega Dancer / Fahrgeschäften:** `setLightOff` im S2L-Lauflicht schaltet nicht mehr über `ExecuteAllLights(false)` die komplette Fahrgeschäft-Beleuchtung aus.

---

## v1.1.3 (2026-11-29)

### Verbesserungen & Bugfixes
- **S2L-Schutz & sauberer Startzustand:**
  - S2L-Effekt-Haken (`Strobo`, `Nebel`, `Flamme`, `LED`) schalten im Spiel nichts mehr aus/um, solange **S2L-Licht** selbst ausgeschaltet ist.
  - Beim Spielstart sind `_s2lLightActive` / `s2lRunning` garantiert `false` und alte Rest-Dateien (`command.json`, `command_telemetry.json`) werden bereinigt.
- **`UpdateSpeedSeeker` & Multiplayer-Sync:**
  - Zielgeschwindigkeiten (`_targetPlateSpeed`, `_targetCrossSpeed`) werden nach Erreichen (`<= 0.003f`) für **alle** Zielwerte auf `null` zurückgesetzt sowie bei Motor-Aus und Not-Aus geleert, damit manuelle Poti-Änderungen nicht mehr überschrieben werden.
  - `ApplyInternalPotiSpeed` sendet beim Hoch-/Runterfahren gedrosselt (alle 120 ms) und bei Zielerreichung zuverlässig `SendNetReliable` / `SendNetReliableToOwner`.
- **`ProcessCommands()` & `WriteLightCmds()`:**
  - `command.json` (`_cmdPath`) wird nach vollständigem JSON-Einlesen (Prüfung auf `}`) gelöscht, damit Befehle nicht alle 20 ms erneut ausgeführt werden.
  - `collectTokens` und `setS2LLight` werden vor dem `!IsLocalOperatorSeated()`-Abbruch verarbeitet; `audioPlay` reagiert nur noch auf `true`.
  - `setTLLedStrobo` schaltet nicht mehr versehentlich das Haupt-Strobo (`ExecuteStrobo`), `setLightOff` schaltet Lichter über `ExecuteAllLights(false)` wieder aus, und `setMHGoboRot` / `setMHGoboRotation` skalieren negative & positive Werte einheitlich.
- **Sound Express Bügel, S2L-Status & Stabilität:**
  - `setSoundExpressHarness` setzt jetzt auch `MusikExpress_Harness.mode` (`Closed` / `Open`) und ruft `Harness_Controller.Open()` auf.
  - Alle `game*`- und `driveReal*`-Statusvariablen für S2L werden laufend aus den Ingame-Controllern synchronisiert; doppelte FFT-Schleife in `UpdateSound2Light()` entfernt, `Clap` statt `Toggle_Clap` verwendet und Thread-Flags als `volatile` markiert.
  - `ResetSceneControllers()` & `UpdateActiveRideBinding()` leeren alle Controller inkl. `_seats` und `_harnessCtrl`; `UpdateAutoCashier()` drosselt Client-Netzwerkpakete per Cooldown.

---

## v1.1.2 (2026-11-28)

### Neu & Verbesserungen
- **Bühnen-Anmeldeschutz (`IsStageRightsSelfControlled`):** Die Bühne (DJ-/LJ-Pult) wird nur noch gebunden und gesteuert, wenn der lokale Spieler dort auch aktiv angemeldet ist (`Leave_Button` aktiv / `Can_Use`).
- **Rotator (`SpaceTrainer_Controller`), DJ-DMX Deck & komplette Licht-Matrizen:** Volle Steuerung für Rotator inkl. AutoDrive Touren 1–5, DJ-Pult (`setMHProg`, `setMHLightProg`, `setMHSpeed`), `setLedWallSpeed`-Fix sowie alle 42/40/15/32 Programme im Web-Fahrpult.

---

## v1.1.1 (2026-11-27)

### Verbesserungen & Fehlerbehebungen
- **Sauberes Beenden bei Steam:** `FairgroundTelemetry.dll` übergibt beim Starten des Web-Servers jetzt die eigene Spiel-PID (`FAIRGROUND_GAME_PID`) an `server.js`. Sobald `Fairground Online.exe` geschlossen wird, beendet sich `node.exe` innerhalb von ~1,5 Sekunden selbst, sodass Steam nicht mehr auf *„Wird ausgeführt“* hängen bleibt.

---

## v1.1.0 (2026-11-21)

### Neu: Sound Express (Musik Express) Unterstützung
- Komplette Einbindung von **Sound Express** (`MusikExpress_Controller`) in `FairgroundTelemetry.dll` und im Web-Fahrpult:
  - Neuer Tab **`🎵 SOUND EXPRESS`** im Web-Fahrpult im einheitlichen Design der anderen Pulte (Vertikal-Fader, Speed-Presets, LED-Schalter).
  - Live-Telemetrie & **20-Plätze-Sicherheitsmatrix** (Grün = besetzt & Bügel zu, Rot/Gelb = besetzt & Bügel offen, Grau = leer) inkl. `MusikExpress_Harness.mode`-Erkennung.
  - Steuerung für **Motor & Fahrt**, **Freigabe (Dispatch)**, **Geschwindigkeits-Poti**, **Richtung (Vorwärts 0 / Rückwärts 1)**, **Turbo (Advanced)**, **Hupe / Sirene**, **Bügel**, **System Reset** und **Not-Aus**.
  - **S2L-Kompatibilität** für Licht, Moving Heads, Strobo, Nebel & Gäste-Reaktionen am Sound Express.
  - **8 Sound Express AutoDrive-Touren** mit sanfter Anfahrt (`10–15%`), dynamischen Tempo-Wechseln, gezielten Sirenen-Akzenten, echtem Richtungswechsel (Vorwärts & Rückwärts) und sicherer Stillstandserkennung (`canOpenHarness`) vor dem Ausstieg.

### Neu: Booster (Turaka) Tour 3
- Neue dynamische **Tour 3: THE REAL PROPELLER SHOW** mit sanften Starts, Gegenschwüngen und sauberem Park-Ablauf eingebaut.

### Verbesserungen & Fehlerbehebungen
- **MegaDance AutoDrive-Laufzeiten korrigiert:** Exakt gemessene Basis-Laufzeiten (`tourBaseScaledMs` / `tourBaseFixedMs`) für alle Touren, sodass 3–4 Min Touren wieder genau der eingestellten Dauer entsprechen (statt ~6 Min).
- **3-Sekunden-Drossel beim Abkassieren:** `collectTokens` wird jetzt global über alle Fahrgeschäfte höchstens alle 3 Sekunden ausgeführt, damit der Ticket-Einzug natürlicher wirkt.
- **Kein doppelter Browser-Tab:** `FairgroundTelemetry.dll` wartet beim Spielstart bis zu ~5,4 Sekunden auf einen bereits offenen Fahrpult-Tab (`/api/has-clients`), bevor ein neuer Tab geöffnet wird.
- **Saubere FX-Ansicht:** Nicht vorhandene Effekte (z. B. Feuerstoß & Seifenblasen beim Sound Express) werden im jeweiligen Tab ausgeblendet.

---

## v1.0.0-beta (2026-11-18)
- Erste Beta-Version für Fairground Online v1.1.3 (MegaDance, Booster, Xplosion, Pinball, S2L & Web-Fahrpult).
