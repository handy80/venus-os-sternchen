# Venus OS — Wohnmobil Sternchen

Konfiguration, Skripte und Anpassungen für das Victron/Venus OS Setup im Wohnmobil "Sternchen".

## Hardware

| Komponente | Details |
|---|---|
| GX-Gerät | Raspberry Pi 4 Model B, 2 GB RAM |
| Venus OS | v3.75 (large) |
| Wechselrichter/Ladegerät | Victron (VE.Bus, ttyUSB0) |
| MPPT Solar | 2× Victron MPPT (ttyUSB2, ttyUSB3) |
| Batterien | 6× ective LC 300L, 300 Ah, LiFePO4, 12V/4S |
| Gesamt-Kapazität | 1800 Ah (aktuell 5 aktiv, 1 ausgefallen) |
| BMS | Topband (aiobmsble_topband_bms via Bluetooth) |
| Bluetooth-Adapter | CSR USB-Dongle (00:1A:7D:DA:71:13), USB 2.0 Port, 0.5m Verlängerungskabel |
| Router | Teltonika RUTX50 (GPS-Quelle) |

## BMS MAC-Adressen

| Service | MAC | Status |
|---|---|---|
| dbus-blebattery.0 | 30:55:44:37:42:CA | ⚠️ ausgefallen |
| dbus-blebattery.1 | 30:55:44:37:42:CC | ✅ aktiv |
| dbus-blebattery.2 | 30:55:44:37:27:B3 | ✅ aktiv |
| dbus-blebattery.3 | 30:55:44:37:23:14 | ✅ aktiv |
| dbus-blebattery.4 | 30:55:44:37:35:55 | ✅ aktiv |
| dbus-blebattery.5 | 30:55:44:37:27:B0 | ⚠️ instabil |

## Software-Komponenten

### dbus-serialbattery
- **Version:** v2.1.20260515dev (nightly — notwendig für aiobmsble_topband_bms Support)
- **Pfad auf Venus OS:** `/data/apps/dbus-serialbattery/`
- **Konfiguration:** [`dbus-serialbattery/config.ini`](dbus-serialbattery/config.ini)
- **Installationsbefehl:**
  ```bash
  ssh root@<venus-ip>
  bash /data/apps/dbus-serialbattery/install.sh --nightly
  ```

### dbus-aggregate-batteries
- **Version:** v4.3.20260611-beta (nightly)
- **Pfad auf Venus OS:** `/data/apps/dbus-aggregate-batteries/`
- **Konfiguration:** [`dbus-aggregate-batteries/config.ini`](dbus-aggregate-batteries/config.ini)
- **Gepatchte Datei:** [`dbus-aggregate-batteries/dbus-aggregate-batteries.py`](dbus-aggregate-batteries/dbus-aggregate-batteries.py)
- **Installationsbefehl:**
  ```bash
  wget -O /tmp/install.sh https://raw.githubusercontent.com/Dr-Gigavolt/dbus-aggregate-batteries/main/install.sh
  bash /tmp/install.sh  # Option 3: nightly wählen
  ```
- **Hinweis zum Patch:** Siehe [`CHANGELOG.md`](CHANGELOG.md) — PR #161 an upstream eingereicht.

### Node-RED GPS Flow
- **Funktion:** Teltonika RUTX50 GPS-Daten via MQTT → Victron Virtual GPS (dbus)
- **Flow-Datei:** [`node-red/flows.json`](node-red/flows.json)
- **Import:** In Node-RED UI (http://\<venus-ip\>:1880) über Menü → Import → JSON einfügen
- **Voraussetzung:** Venus OS MQTT on LAN aktivieren: Settings → Services → MQTT on LAN → on

### BLE Service Scripts
- **Pfad:** [`services/`](services/)
- **Funktion:** Startup-Delay pro BMS-Instanz verhindert BlueZ-Kollisionen beim gleichzeitigen Verbindungsaufbau

## Neuinstallation (Schritt für Schritt)

1. Venus OS large auf Raspberry Pi 4 installieren
2. SSH-Zugang einrichten (Key `~/.ssh/id_venus`)
3. Bluetooth: eingebautes RPi4-BT deaktivieren (`BLUETOOTH_USE_USB = True`), CSR USB-Dongle an schwarzem USB 2.0 Port
4. In Venus OS GUI: Settings → Bluetooth → Disabled
5. dbus-serialbattery nightly installieren
6. `dbus-serialbattery/config.ini` nach `/data/apps/dbus-serialbattery/config.ini` kopieren
7. `bash /data/apps/dbus-serialbattery/enable.sh` ausführen
8. dbus-aggregate-batteries nightly installieren
9. `dbus-aggregate-batteries/config.ini` nach `/data/apps/dbus-aggregate-batteries/config.ini` kopieren
10. Patch `dbus-aggregate-batteries.py` nach `/data/apps/dbus-aggregate-batteries/` kopieren
11. Service Scripts aus `services/` nach `/service/dbus-blebattery.X/run` kopieren
12. `bash /data/apps/dbus-aggregate-batteries/restart.sh`
13. Node-RED GPS Flow importieren
14. Venus OS neu starten

## Verbindung

```
ssh -i ~/.ssh/id_venus root@192.168.1.40
```
