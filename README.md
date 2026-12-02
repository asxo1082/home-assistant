# Home Assistant – Familie Seelen

Archiv der Home-Assistant-Konfiguration. Privat. Keine Zugangsdaten im Repository (siehe `.gitignore`).

## Aufbau

| Ordner | Inhalt | Ziel in Home Assistant |
|---|---|---|
| `config/` | `configuration.yaml`, `automations.yaml` | `/config/` |
| `config/custom_templates/` | Jinja-Makros (Kostal, Müll, Schule, Vertrag) | `/config/custom_templates/` |
| `config/scripts/` | Skripte | Einstellungen → Skripte (YAML-Modus) |
| `dashboards/` | Dashboards im Raw-Format | Dashboard → ⋮ → Raw-Konfigurationseditor |
| `docs/` | Notizen zu Anlage und Netzwerk | – |

## Regeln

- **Dieses Repository ist die Quelle aller Stände.** Jede Anpassung startet mit dem Stand von hier und endet mit einem Commit hier.
- Dieses Repository ist ein Archiv. Änderungen in Home Assistant landen nicht automatisch hier.
- Vor jedem Neustart: Entwicklerwerkzeuge → YAML → Konfiguration prüfen.
- Passwörter gehören in den Passwortmanager, nicht in Dashboards oder Dateien hier.

## Offene Punkte

- 01.01.2027 Tarifwechsel, alles in einem Schritt:
  - Vertragswechsel läuft automatisch (Automation „Tarif: Vertragswechsel übernehmen“) – nur prüfen, ob Push kam und Werte stimmen
  - Monatsdiagramme (Energie → Monate) auf `sensor.netzbezug_gesamt_gefiltert` / `sensor.einspeisung_gesamt_gefiltert` umstellen
  - „Abschlag empfohlen“ umbauen: Jahresprognose ÷ 12 mit neuem Tarif statt Restbetrag auf Dezember
  - Hinweis: „Winter kWh/Monat“ realistisch ~1.450 (Okt 1.316, Nov ~1.450)
- Bewässerung: Pumpe läuft weiter, wenn die letzte Zone einzeln ausgeschaltet wird → Automation „Pumpe aus, wenn keine Zone an“
- Gute Nacht: Außenlicht-Schritte doppelt zu „Außen an“ → durch `script.aussen_an` ersetzen
- Archiv: Theme Glass Navy sowie Dashboards Tablet und Standorte im Live-Stand fehlen

## Stand

- 18.11.2026: Erstbestand. Energie-Automatik neu (Wallbox/Speicher), Kostal-Störungsmeldung, Statuskarte im Energie-Dashboard. HA-Version 2026.11 (HACS → Marketplace).
- 23.11.2026: Energie-Dashboard, Reiter Live: neue Karte „Energiefluss“ (Kopfzeile mit Status und Autarkie, Power-Flow in Originalfarben, Tageswerte PV/Haus/Netz/Speicher; dunkler Glow-Stil wieder entfernt, im hellen Theme unlesbar). Wallbox heißt dort „Auto“ und zeigt die geladene kWh der Sitzung; Auto-Ladestand fehlt (keine Tesla-Integration).
- 23.11.2026 (2): Energie Live aufgeräumt: vier Kacheln Solar/Haus/Netz/Batterie zeigen je „jetzt“ (Leistung) und „heute“ (Energie); Kopfzeile und Tageswerte-Zeile unter dem Energiefluss entfernt; Strompreis-Kachel in den Abschnitt Strompreis verschoben. Tesla-Anbindung bewusst verworfen.
- 23.11.2026 (3): Statistik-Ausreißer 08.11. 21:00 (Netzbezug +41.078 kWh, Einspeisung) von Hand korrigiert. Neu: gefilterte Zähler Netzbezug/Einspeisung (ignorieren Sprünge nach unten) und Automation „Kostal: Zählersprung melden“ für alle sechs Kostal-Gesamtzähler.
- 23.11.2026 (4): Tarifwechsel mit Datum: `input_datetime.tarifwechsel_ab` + Felder „Neuer Tarif“ (Arbeitspreis, Grundpreis, Abschlag); Automation übernimmt sie am Stichtag in die aktuellen Felder und meldet per Push (holt nach, falls HA aus war).
- 23.11.2026 (5): Tarif-Eingaben umgebaut zu „Aktueller Vertrag“ / „Nächster Vertrag“ (Anbieter, Beginn, Mindestlaufzeit 12/24 Monate, Kündigungsfrist, Preise, Abschlag). Sensoren Vertragsende / Kündigen bis / Tage bis Kündigungsfrist (`custom_templates/vertrag.jinja`), Push 60/30/14/7/1 Tage vor Kündigungsfrist. Wechsel wird auch nachträglich sofort übernommen; Felder „Nächster Vertrag“ werden danach geleert.
- 23.11.2026 (6): Fix Vertrag: Entitäts-IDs heißen `sensor.vertrag_kundigen_bis` / `sensor.vertrag_tage_bis_kundigungsfrist` (HA entfernt Umlaute). Vertragswechsel bei Eingabe nur, wenn Beginn in der Vergangenheit liegt; Prüfung nach der 3-Minuten-Wartezeit wiederholt.
- 30.11.2026: Energie → Monate: Kachel „Haus ohne Wallbox“ (Gesamtverbrauch − Wallbox, Netzbezug − Wallbox inkl. €, Hinweis ab wann die Wallbox erfasst ist). Basis war der Live-Stand aus HA.
- 30.11.2026 (2): Neu „Auto aus dem Netz“: `sensor.auto_netzbezug_leistung` = min(Wallbox, Netzbezug), Integration `sensor.auto_netzbezug_gesamt`, Zähler `sensor.auto_netz_kwh_monat` / `_jahr`. Ab 2027 rechnet „Haus ohne Auto“ damit statt mit der ganzen Wallbox-Menge; Wallbox-Kachel zeigt „davon Netz“. Genau nur mit eingeschaltetem Entladeschutz (Batterie nicht ins Auto).
- 02.12.2026: Tibber-Entfernung zurückgenommen. Stattdessen Schalter `input_boolean.tibber_tarif_aktiv` (Kachel oben im Reiter Tarife): Aus = alle Tibber-Karten und -Zeilen ausgeblendet und Tibber-Laden der Wallbox gesperrt (auch im Modus „Smart“). Nord Pool und Simulation sammeln im Hintergrund weiter.
- 02.12.2026 (2): Tarife-Reiter umgebaut: eigene Karten „Aktueller Vertrag“, Statuszeile `sensor.vertrag_status` (Wechsel geplant / Laufzeit + Kündigungsfrist), „Neuen Vertrag eintragen“ (`input_boolean.vertrag_neu_eingeben`) und „Nächster Vertrag“ (nur sichtbar, wenn geplant oder geöffnet). Grundpreis wahlweise pro Monat oder pro Jahr (`input_select.vertrag_grundpreis_einheit` / `_neu_`), Berechnungen nutzen `sensor.grundpreis_jahr`. Keine Kündigungs-Erinnerung, solange ein Folgevertrag eingetragen ist.
- 02.12.2026 (3): Fix: Entitäts-IDs heißen `binary_sensor.nachster_vertrag_geplant` / `_sichtbar` (HA macht aus „ä“ ein „a“). Merke: bei Namen mit Umlauten immer die ID ohne Umlaut verwenden.
- 02.12.2026 (4): Zählerstand bei Vertragsbeginn (Bezug 1.8.0, Einspeisung 2.8.0, Ablesedatum) unter Tarife → Aktueller Vertrag, von Hand vom EMH-Zähler. Beim Vertragswechsel: Felder geleert, Ablesedatum = Beginn, Kostal-Netzbezug gemerkt (`sensor.netzbezug_seit_vertragsbeginn` als Richtwert). Push-Erinnerung am Vorabend 20 Uhr und am Wechseltag 10/18 Uhr, solange nichts eingetragen ist.
