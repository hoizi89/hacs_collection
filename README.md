# Home Assistant Kollektion

Meine Home Assistant Integrationen, Lovelace-Karten und Blueprints.

## Schnellinstallation

Kopiere diese URL und füge sie als **ein** Custom Repository in HACS hinzu - die README erklärt den Rest:

```
https://github.com/hoizi89/hacs_collection
```

---

## Integrationen

### Kirchham Müllabfuhr
Müllabfuhr-Termine für die Gemeinde Kirchham (OÖ)

| | |
|---|---|
| **Repository** | `https://github.com/hoizi89/hacs_kirchham_waste` |
| **Kategorie** | Integration |
| **Features** | Restmüll, Bio, Papier, Gelbe Tonne mit Gebietsauswahl |

---

### Wasser Residuum
Wasserverbrauch-Tracking und Residuum-Berechnung

| | |
|---|---|
| **Repository** | `https://github.com/hoizi89/wasser_residuum` |
| **Kategorie** | Integration |
| **Features** | Wasserverbrauch, Leckage-Erkennung, Statistiken |

---

### PV Management
Photovoltaik-Management mit Amortisation und Verbrauchsempfehlung

| | |
|---|---|
| **Repository** | `https://github.com/hoizi89/pv_management` |
| **Kategorie** | Integration |
| **Features** | Eigenverbrauch, Einspeisung, Amortisationsrechnung |

---

### Advanced Switches
Virtuelle Geräte aus Smart-Steckdosen mit Energiemessung

| | |
|---|---|
| **Repository** | `https://github.com/hoizi89/advanced_switches` |
| **Kategorie** | Integration |
| **Status** | ✅ In HACS Default (kein Custom Repo nötig!) |

---

## Lovelace Karten

### Waste Collection Card
Schöne Karte für Müllabfuhr-Termine mit Animationen

| | |
|---|---|
| **Repository** | `https://github.com/hoizi89/hacs_waste_card` |
| **Kategorie** | Lovelace |
| **Features** | Animationen, Badges, automatische Entity-Erkennung |

**Beispiel:**
```yaml
type: custom:waste-collection-card
entity_prefix: sensor.mullabfuhr_kirchham_
```

---

## Blueprints

### HA Blueprints Collection

| | |
|---|---|
| **Repository** | `https://github.com/hoizi89/ha-blueprints` |
| **Installation** | Manuell (YAML importieren) |

---

## Installation Guide

### HACS Custom Repositories hinzufügen

1. **HACS öffnen** in Home Assistant
2. **Integrationen** oder **Frontend** auswählen (je nach Typ)
3. **Drei-Punkte-Menü** (oben rechts) → **"Benutzerdefinierte Repositories"**
4. **URL** des Repos eingeben
5. **Kategorie** auswählen:
   - `Integration` für Backend-Integrationen
   - `Lovelace` für Frontend-Karten
6. **Hinzufügen** → **Installieren**
7. **Home Assistant neustarten**

### Alle Repos auf einmal

Füge diese Repos als Custom Repositories hinzu:

| URL | Kategorie |
|-----|-----------|
| `https://github.com/hoizi89/hacs_kirchham_waste` | Integration |
| `https://github.com/hoizi89/wasser_residuum` | Integration |
| `https://github.com/hoizi89/pv_management` | Integration |
| `https://github.com/hoizi89/hacs_waste_card` | Lovelace |

**Advanced Switches** ist bereits in HACS Default - einfach in HACS suchen!

---

## Support

Bei Fragen oder Problemen:
- GitHub Issues im jeweiligen Repository öffnen
- Oder direkt kontaktieren

---

Made with ❤️ in Oberösterreich
