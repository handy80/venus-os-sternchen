## 2026-07-14

### Bugfix: MAX_CELL_VOLTAGE korrigiert — MPPTs wurden auf Float-Spannung begrenzt

**Problem:** Die MPPTs lieferten deutlich weniger Leistung als möglich (5×200W String: ~300W statt 500-700W).

**Ursache:** `MAX_CELL_VOLTAGE = 3.450V` (= 13.8V gesamt) entsprach der **Erhaltungsladespannung (Float)** der ective LC300L, nicht der Absorption-Spannung. Die MPPTs erhielten vom dbus-aggregator nur 13.8V als CVL — sie dachten permanent, die Batterien seien fast voll, und reduzierten den Ladestrom entsprechend.

**Diagnose:** Laut ective LC300L Datenblatt:
- Empfohlene Ladespannung (Absorption): **14,6V**
- BMS Überladungsschutz: < 14,4V (3,6V/Zelle)
- Erhaltungsladung (Float): 13,8V

**Fix:**
```
MAX_CELL_VOLTAGE   = 3.600   (vorher: 3.450) → 14.4V Absorption
FLOAT_CELL_VOLTAGE = 3.375   (unverändert)   → 13.5V Float
CELL_VOLTAGES_WHILE_CHARGING = 3.650, 3.600, 3.575, 3.550, 3.375
```

**Ergebnis:** CVL sofort von 13.8V auf 14.4V auf allen BMS, Aggregator und MPPTs gesetzt. Morgen tagsüber prüfen ob die Leistung steigt.

---

# Changelog

Alle Änderungen am Venus OS Setup für Wohnmobil Sternchen.

---

## 2026-07-06 (Nachtrag)

### Bekanntes Problem: bluetoothd-Zustand nach restart.sh

Nach `bash /data/apps/dbus-serialbattery/restart.sh` können BMS-Prozesse hängen bleiben ohne sich auf dem dbus zu registrieren. Ursache: bluetoothd gerät durch den gleichzeitigen Stopp aller BLE-Verbindungen in einen inkonsistenten Zustand.

**Lösung — nach jedem restart.sh zusätzlich ausführen:**
```bash
/etc/init.d/bluetooth stop && sleep 3 && /etc/init.d/bluetooth start
```

**Vollständiger Neustart-Befehl:**
```bash
bash /data/apps/dbus-serialbattery/restart.sh
/etc/init.d/bluetooth stop && sleep 3 && /etc/init.d/bluetooth start
sleep 30
bash /data/apps/dbus-aggregate-batteries/restart.sh
```

---

## 2026-07-06

### dbus-serialbattery: Initiale Konfiguration

**Datei:** `dbus-serialbattery/config.ini`

Vollständige Erstkonfiguration für 6× ective LC 300L (aiobmsble_topband_bms via Bluetooth).

| Parameter | Wert | Begründung |
|---|---|---|
| `BMS_TYPE` | `aiobmsble_topband_bms` | Topband BMS via Bluetooth — nur in nightly verfügbar |
| `BLUETOOTH_BMS` | 6 MAC-Adressen | Alle 6 Batterien individuell adressiert |
| `BLUETOOTH_USE_USB` | `True` | Eingebautes RPi4-BT inkompatibel (RTL8761BEU, Kernel 5.10). CSR USB-Dongle an USB 2.0 Port notwendig |
| `BLUETOOTH_USE_POLLING` | `True` | Stabilere Verbindung als aktive Callbacks bei aiobmsble |
| `BLUETOOTH_FORCE_RESET_BLE_STACK` | `False` | Kein BLE-Stack-Reset nötig — Reset würde bei 5+ parallelen Verbindungen mehr Instabilität erzeugen |
| `MAX_BATTERY_CHARGE_CURRENT` | `100.0` | Konservativer Wert (0.33C) statt Datenblatt-Maximum (150A/0.5C) für Langlebigkeit |
| `MAX_BATTERY_DISCHARGE_CURRENT` | `200.0` | Dauerstrom laut ective LC 300L Datenblatt (Spitzenstrom 400A nicht verwendet) |
| `MIN_CELL_VOLTAGE` | `2.900` | LiFePO4-Standard-Entladeschlussspannung |
| `MAX_CELL_VOLTAGE` | `3.450` | LiFePO4-Standard-Ladeschlussspannung (Bulk/Absorption) |
| `FLOAT_CELL_VOLTAGE` | `3.375` | Ruhespannung nach Vollladung |
| `CVCM_ENABLE` | `True` | Dynamische Float-Umschaltung — schont LiFePO4-Zellen erheblich |
| `CCCM_CV_ENABLE` / `DCCM_CV_ENABLE` | `True` | Zellspannungsbasierte Strombegrenzung — schützt schwache Zellen bei 6 parallel geschalteten BMS |
| `CCCM_SOC_ENABLE` / `DCCM_SOC_ENABLE` | `False` | SoC-Genauigkeit bei BLE-BMS nicht zuverlässig genug für Strombegrenzung |
| `BLOCK_ON_DISCONNECT` | `False` | BLE-Verbindungen können kurz unterbrechen — 30 Min. Puffer sinnvoll statt sofortigem Shutdown |
| `BATTERY_CAPACITY` | `300` | 300 Ah pro Batterie (ective LC 300L) — aiobmsble meldet Kapazität nicht selbst |
| `POLL_INTERVAL` | `2` | 2s statt Standard 1s — Log-Analyse zeigte Polling-Überschreitungen bei 1s; vom Treiber selbst empfohlen |
| `SOC_CALCULATION` | `False` | BMS-eigener SoC (Coulomb-Zähler) ist zuverlässiger als Treiberberechnung |
| `AUTO_RESET_SOC` | `True` | SoC-Reset auf 100% beim Wechsel Absorption→Float |

---

### dbus-aggregate-batteries: Initiale Konfiguration + Bugfix

**Datei:** `dbus-aggregate-batteries/config.ini`

| Parameter | Wert | Begründung |
|---|---|---|
| `NR_OF_BATTERIES` | `5` | Aktuell 5 aktiv (BMS 0 / 42:CA ausgefallen). Bei Reparatur auf 6 erhöhen. |
| `NR_OF_CELLS_PER_BATTERY` | `4` | LiFePO4 12V = 4S (4 Zellen × 3.2V = 12.8V nominal) |
| `NR_OF_MPPTS` | `2` | 2 Victron MPPT Solar-Laderegler (ttyUSB2 + ttyUSB3) |
| `OWN_CHARGE_PARAMETERS` | `False` | CVL/CCL/DCL von dbus-serialbattery übernehmen — dort bereits korrekt für LiFePO4 konfiguriert |
| `KEEP_MAX_CVL` | `True` | Ausdrücklich empfohlen von mr-manuel für Multi-Batterie-Setups. CVL bleibt auf Maximum bis alle Batterien in Float — verhindert dass die schwächste Batterie die anderen beim Laden ausbremst |
| `CURRENT_FROM_VICTRON` | `False` | Kein SmartShunt vorhanden — Strom vom BMS |
| `OWN_SOC` | `False` | Gewichteter BMS-SoC-Durchschnitt ausreichend |
| `MAX_CELL_VOLTAGE` | `3.45` | Identisch zu dbus-serialbattery — für CVL-Schutz bei Einzelzell-Überspannung |
| `MIN_CELL_VOLTAGE` | `2.90` | Identisch zu dbus-serialbattery |
| `BATTERY_INSTANCE_NAME_PATH` | `/Serial` | Seriennummer ist persistent über Neustarts — CustomName geht nach dbus-serialbattery-Restart verloren |
| `LOG_PERIOD` | `300` | Status-Log alle 5 Minuten |

**Bugfix:** `dbus-aggregate-batteries/dbus-aggregate-batteries.py`

aiobmsble_topband_bms liefert keine Temperaturdaten (alle Werte `None`). Das verursachte zwei `TypeError`-Abstürze und dauerhaften Restart-Loop:

1. `Temperature += None` — Fix: `_temp = ...; Temperature += _temp if _temp is not None else 0`
2. `max(MaxCellTemp_dict, key=...)` mit ausschließlich `None`-Werten — Fix: Dict vor `max()`/`min()` nach `None` filtern

PR an upstream eingereicht: https://github.com/Dr-Gigavolt/dbus-aggregate-batteries/pull/161

---

### Node-RED GPS Flow: Erstinstallation

**Datei:** `node-red/flows.json`

Teltonika RUTX50 → MQTT Topic `teltonika` → Node-RED → `com.victronenergy.gps.virtual_virtualgps001`

Gemappte Felder (Teltonika JSON → Victron dbus):

| Teltonika | dbus-Pfad | Typ |
|---|---|---|
| `GPS.latitude` | `/Position/Latitude` | float |
| `GPS.longitude` | `/Position/Longitude` | float |
| `GPS.altitude` | `/Altitude` | float |
| `GPS.speed` | `/Speed` | float |
| `GPS.satellites` | `/NrOfSatellites` | integer |
| `GPS.fix_status` | `/Fix` | integer |

**Wichtige Fixes beim Aufbau:**
- `mqtt-broker` Node: Key muss `broker` heißen (nicht `server`) in Node-RED 4.x
- `pathObj.type` für Integer-Pfade muss `"integer"` sein (nicht `"int"`) — sonst schreibt victron-output-custom nicht
- Integer-Werte (`Fix`, `NrOfSatellites`): `Math.round(Number(payload))` im function-Node für korrekten JS-Integer-Typ (BlueZ dbus-Lib prüft `Number.isInteger()`)
- Venus OS MQTT LAN muss aktiviert sein: iptables blockiert Port 1883 für externe Verbindungen wenn deaktiviert

---

### BLE Service Scripts: Startup-Delay

**Dateien:** `services/dbus-blebattery.X.run`

Gestaffelter Start-Delay verhindert BlueZ-Kollisionen (`org.bluez.Error.InProgress`) beim gleichzeitigen Verbindungsaufbau mehrerer BMS nach Neustart oder Crash.

| Service | Delay |
|---|---|
| dbus-blebattery.0 | 0s |
| dbus-blebattery.1 | 4s |
| dbus-blebattery.2 | 8s |
| dbus-blebattery.3 | 12s |
| dbus-blebattery.4 | 16s |
| dbus-blebattery.5 | 20s |

**Hintergrund:** Die Kollisionen entstehen nicht beim regulären Polling, sondern wenn mehrere BMS-Prozesse gleichzeitig reconnecten (z.B. nach bluetoothd-Neustart oder Absturz). Der Delay streckt den initialen Verbindungsaufbau auf 20 Sekunden — nach dem ersten erfolgreichen Verbindungsaufbau laufen alle Instanzen zeitlich unabhängig voneinander.
