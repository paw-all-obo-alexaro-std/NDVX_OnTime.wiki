# Die Klasse `time_public`
In Objekten der Klasse `time_public` können Zeiten gespeichert werden.
## Konstruktoren
> Die Klasse enthält keine benutzerdefinierten Konstruktoren.
#### `time_public`
* **Parameter** `(void)
Dem Objekt wird die Zeit _1.1.0000, 00:00.000.000.000_ zugewiesen.

## Eigenschaften
### public:
---
#### `nsec`
* **Typ:** `unsigned short`
* **Beschreibung:** Die Nanosekunde (ns).
---
#### `mysec`
* **Typ:** `unsigned short`
* **Beschreibung:** Die Mykrosekunde (µs).
---
#### `msec`
* **Typ:** `unsigned short`
* **Beschreibung:** Die Millisekunde (ms).
---
#### `sec`
* **Typ:** `unsigned char`
* **Beschreibung:** Die Sekunde (s).
---
#### `min`
* **Typ:** `unsigned char`
* **Beschreibung:** Die Minute (min).
---
#### `hour`
* **Typ:** `unsigned char`
* **Beschreibung:** Die Stunde (h).
---
#### `day`
* **Typ:** `unsigned char`
* **Beschreibung:** Der Tag (d).
---
#### `month`
* **Typ:** `unsigned char`
* **Beschreibung:** Der Monat.
---
#### `year`
* **Typ:** `unsigned short`
* **Beschreibung:** Das Jahr (a).
---
## Methoden
### public:
---
#### `check`
* **Rückgabetyp:** `int`
* **Parameter:** `(void)`
* **Rückgabewerte:**
    * `0`**:** Gültige Zeitangabe
    * `1`**:** Kommt nicht vor
    * `2`**:** Monat ungülig
    * `3`**:** Tag ungültig
    * `4`**:** Stunde ungültig
    * `5`**:** Minute ungültig
    * `6`**:** Sekunde ungültig
    * `7`**:** Millisekunde ungültig
    * `8`**:** Mykrosekunde ungültig
    * `9`**:** Nanosekunde ungültig
---