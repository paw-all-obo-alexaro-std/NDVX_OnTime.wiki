# Die Klasse `time_private`
In Objekten der Klasse `time_private` können Zeiten gespeichert werden. Im unterschied zu `time_pulic` sind sämtliche Eigenschaften im `private`-Bereich definiert. Der Zugriff erfolgt über Methoden.
## Konstruktoren
#### `(void)`
#### `(unsigned short pyear, unsigned char pmonth, unsigned char pday, unsigned char phour, unsigned char pmin, unsigned char psec, unsigned short pmsec, unsigned short pmysec, unsigned short pnsec)`
#### `(unsigned short pyear, unsigned char pmonth, unsigned char pday, unsigned char phour, unsigned char pmin, unsigned char psec)`
#### `(unsigned short pyear, unsigned char pmonth, unsigned char pday)`
#### `(unsigned char phour, unsigned char pmin, unsigned char psec, unsigned short pmsec, unsigned short pmysec, unsigned short pnsec)`
#### `(unsigned char phour, unsigned char pmin, unsigned char psec)`
#### `(unsigned char phour, unsigned char pmin)`
Dem Objekt wird die Zeit _1.1.0000, 00:00.000.000.000_ zugewiesen.  
**Ausnahme:**  
Wenn **alle** gegebenen Parameter gültig sind, werden sie verwendet und nur Felder, die in der Überladung nicht berücksichtigt sind, werden mit Standardwerten gefüllt.
## Eigenschaften
### private:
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
#### `set`
* **Rückgabetyp:** `int`
* **Parameter:** `(unsigned short pyear, unsigned char pmonth, unsigned char pday, unsigned char phour, unsigned char pmin, unsigned char psec, unsigned short pmsec, unsigned short pmysec, unsigned short pnsec)`
* **Rückgabewerte:**
    * `0`**:** Gültige Zeitangabe
    * `1`**:** Ungültige Zeitangabe  
Funktioniert genau wie der Konstruktor `(unsigned short pyear, unsigned char pmonth, unsigned char pday, unsigned char phour, unsigned char pmin, unsigned char psec, unsigned short pmsec, unsigned short pmysec, unsigned short pnsec)`.  
Bei gültiger Zeitangabe wurden die Parameter als Eigenschaften übernommen.
---