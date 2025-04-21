# Die Klasse `time_private` _seit 0.0.3_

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

#### `set_nsec`, `set_mysec`, `set_msec`, `set_sec`, `set_min`, `set_hour`, `set_day`, `set_month`, `set_year`

* **Rückgabetyp:** `int`

* **Parameter:** `(unsigned short pnsec)`, `(unsigned short pmysec)`, `(unsigned short pmsec)`, `(unsigned char psec)`, `(unsigned char pmin)`, `(unsigned char phour)`, `(unsigned char pday)`, `(unsigned char pmonth)`, `(unsigned short pyear)`

* **Rückgabewerte:**
    * `0`: Gültige Angabe
    * `1`: Ungültige Angabe

Setzt nur das einzelne Feld des Datums, welches im Funktionsname angegeben ist, prüft aber auch, ob angegebene Daten gültig sind.

---

#### `get_nsec`, `get_mysec`, `get_msec`, `get_sec`, `get_min`, `get_hour`, `get_day`, `get_month`, `get_year`

* **Rückgabetyp:**

Funktion | Rückgabetyp
-------- | --------
`get_nsec` | `unsigned short`
`get_mysec` | `unsigned short`
`get_msec` | `unsigned short`
`get_sec` | `unsigned char`
`get_min` | `unsigned char`
`get_hour` | `unsigned char`
`get_day` | `unsigned char`
`get_month` | `unsigned char`
`get_year` | `unsigned short`

* **Parameter:** `(void)`

Gibt den Wert des Feldes zurück.