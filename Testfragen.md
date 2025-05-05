# KSN – 4. Test

## Beispiele für Testfragen

## 1. **Nennen und beschreiben Sie kurz die Layer des OSI 7-Schichtenmodells.**

#### Antwort:

### 1. Physical Layer / Bitübertragungsschicht
- Versendet die Daten aus dem layer 2 im richtigen Medium(Beispiele: Hub, Repeater)

### 2. Data Link Layer / Sicherungsschicht
- Zuständig für die physikalische Adressierung 
- Geräte die auf dem Layer arbeiten: (Mac-Adressen) Switch, Bridge

### 3. Network Layer / Netzwerkschicht
- Zuständig für die Adressierung der Datensegmente an die richtigen Netzwerke (IP-Adressen)
- Geräte die auf dem Layer arbeiten: Router, Layer-3-Switch

### 4. Transport Layer / Transportschicht
- Zuständig für den Transport der Daten aus den darüber liegenden Layer.
- Arbeitet mit **Ports**.

### 5. Session Layer / Sitzungsschicht
- Ist für den Aufbau der Sitzung verantwortlich der während der gesamten Kommunikation bestehen bleibt.

### 6. Presentation Layer / Darstellungsschicht
- Ist für die Darstellung der Daten zuständig
- abhängig Betriebssystem und Rechnerarchitektur.

### 7. Application Layer / Anwendungsschicht
- Hier kommunizieren die Anwendungen miteinander.


## 2. **Erklären Sie die Port-Nummer. Nennen Sie 3 wichtige well known Ports und deren Aufgabe.**

#### Antwort:
Eine **Port-Nummer** identifiziert einen Dienst oder eine Anwendung auf einem Gerät im Netzwerk.  
Sie gehört zur **Transportschicht (Layer 4)** im OSI-Modell und wird bei **TCP** oder **UDP** verwendet,  
um Daten an das richtige Programm weiterzuleiten.

---

### Drei wichtige Well Known Ports:

| Port | Protokoll | Aufgabe                         |
|------|-----------|----------------------------------|
| 80   | HTTP      | Unverschlüsselte Webseiten       |
| 443  | HTTPS     | Verschlüsselte Webseiten         |
| 25   | SMTP      | Versand von E-Mails              |

## 3. **Wie ist eine IPv4-Adresse aufgebaut und was ist CIDR?  Nennen Sie die drei privaten IPv4-Adressbereiche.**

#### Antwort:

### Aufbau einer IPv4-Adresse:
- Besteht aus **4 Oktetten** (8 Bit je Oktett) → insgesamt **32 Bit**
- Darstellung in **Dezimalform**: z. B. `192.168.0.1`
- Jedes Oktett hat einen Wert von **0 bis 255**

### CIDR (Classless Inter-Domain Routing):
- CIDR gibt die **Subnetzmaske** in Kurzform an: z. B. `192.168.0.1/24`
- Die Zahl nach dem `/` gibt an, wie viele **Bits für das Netz** verwendet werden
- Vorteil: **flexiblere Netzaufteilung** als mit den alten Klassen A–C

---

### Drei private IPv4-Adressbereiche (nicht öffentlich geroutet):

| Klasse | Bereich              | CIDR         |
|--------|----------------------|--------------|
| A      | 10.0.0.0 – 10.255.255.255   | `10.0.0.0/8`   |
| B      | 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` |
| C      | 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` |

## 4. **Was ist eine MAC-Adresse und wie ist diese aufgebaut? Geben Sie ein Beispiel für eine MAC-Adresse an.**  

#### Antwort:

### Was ist eine MAC-Adresse?
- **MAC** steht für *Media Access Control*.
- Sie ist eine **eindeutige Hardware-Adresse** einer Netzwerkkarte.
- Wird auf der **Data Link Layer (Layer 2)** verwendet.
- Wird meist vom Hersteller fest vergeben.

### Aufbau:
- Besteht aus **6 Byte (48 Bit)** → dargestellt in **hexadezimaler Schreibweise**.
- Format: `XX:XX:XX:XX:XX:XX` oder `XX-XX-XX-XX-XX-XX`
- Erste 3 Byte: Herstellerkennung (OUI), letzte 3 Byte: Gerätekennung.

### Beispiel:

00:1A:2B:3C:4D:5E

## 5. **Erklären Sie das TCP (Eigenschaften, TCP-Header).**

#### Antwort:

### Eigenschaften:
- **Transmission Control Protocol**
- Verbindungsorientiert (Aufbau über 3-Wege-Handshake)
- **Zuverlässig** (Bestätigungen, Wiederholungen bei Fehlern)
- **Reihenfolge wird garantiert**
- Arbeitet auf **Transportschicht (Layer 4)**

### TCP-Header – wichtige Felder:
- **Source Port**: Quellport
- **Destination Port**: Zielport
- **Sequence Number**: Reihenfolge der Daten
- **Acknowledgment Number**: Bestätigung empfangener Daten
- **Flags**: z. B. SYN, ACK, FIN für Verbindungssteuerung
- **Window Size**: Flusskontrolle

## 6. **Erklären Sie den 3-Wege-Handshake bei TCP.**

#### Antwort:

Der 3-Wege-Handshake baut eine **verbindungsorientierte TCP-Verbindung** auf:

1. **SYN** → Der Client sendet ein Paket mit dem **SYN-Flag** an den Server, um die Verbindung zu starten.
2. **SYN-ACK** → Der Server antwortet mit einem Paket, das **SYN- und ACK-Flags** gesetzt hat.
3. **ACK** → Der Client bestätigt den Empfang mit einem Paket, das das **ACK-Flag** gesetzt hat.

→ Danach ist die Verbindung **aufgebaut** und der **Datenfluss kann beginnen**.

### Grafik (vereinfacht):

Client → Server: SYN
Server → Client: SYN + ACK
Client → Server: ACK

## 7. **Erklären Sie das UDP (Eigenschaften, Anwendungen, UDP-Header).**

#### Antwort:

### Eigenschaften:
- **User Datagram Protocol**
- **Verbindungslos**
- **Schnell**, aber **nicht zuverlässig** (keine Bestätigung, keine Wiederholung)
- Keine Garantie für Reihenfolge oder Empfang

### Anwendungen:
- Echtzeitanwendungen wie:
  - **VoIP (z. B. Skype)**
  - **Streaming (Audio/Video)**
  - **Online-Gaming**
  - **DNS-Anfragen**

### UDP-Header – wichtige Felder:
- **Source Port**: Quellport
- **Destination Port**: Zielport
- **Length**: Länge des UDP-Pakets
- **Checksum**: Prüfsumme zur Fehlererkennung (optional)

## 8. **Erklären Sie das IP Version 4 (Ziele, Funktionen, IP-Header).**

#### Antwort:

## Ziele
- Eindeutige **Adressierung** von Geräten im Netzwerk
- **Datenübertragung** in Form von Paketen
- **Routing** von Paketen über mehrere Netzwerke

## Funktionen
- **Verbindungslose** und **unzuverlässige** Kommunikation
- Verwendet **32-Bit-Adressen** (z. B. 192.168.0.1)
- Unterstützt **Fragmentierung** und Weiterleitung

## IPv4-Header (Kurzfassung)

| Feld             | Beschreibung                          |
|------------------|----------------------------------------|
| Version          | IP-Version (4)                         |
| Header Length    | Länge des Headers                      |
| TTL              | Lebensdauer des Pakets                 |
| Protocol         | Nächstes Protokoll (z. B. TCP, UDP)    |
| Source Address   | Absender-IP                            |
| Destination Addr | Empfänger-IP                           |

## 9. **Erklären Sie die Segmentierung von großen Daten und die Fragmentierung von Segmenten.**

#### Antwort:

## Segmentierung (durch Transportlayer)
- Große Daten (z. B. von einer Anwendung) werden vom **Transportlayer** (z. B. TCP) in **Segmente** unterteilt.
- Grund: Netzwerke können nur Daten mit begrenzter Größe transportieren.
- Jedes Segment enthält:
  - Teil des ursprünglichen Datenstroms
  - Header mit Steuerinformationen (z. B. Portnummern, Sequenznummern)

## Fragmentierung (durch Netzwerk-Layer / IP)
- Falls ein Segment **größer als die maximale Paketgröße (MTU)** eines Netzwerks ist, wird es im **Netzwerk-Layer (IP)** weiter in **Fragmente** aufgeteilt.
- Jedes Fragment erhält:
  - Einen eigenen **IP-Header**
  - **Fragment-Offset**, um später die richtige Reihenfolge wiederherzustellen

## Beispielablauf:
1. Anwendung → große Datei
2. Transportlayer → Segmentierung in TCP-Segmente
3. Netzwerk-Layer → Fragmentierung in IP-Pakete (falls nötig)
4. Empfänger setzt die Fragmente wieder korrekt zusammen

## 10. **Wozu dient das ARP? Was liefert der Befehl arp -a?**  

#### Antwort:

## Zweck von ARP
- ARP wird verwendet, um **IP-Adressen in MAC-Adressen** (Hardware-Adressen) aufzulösen.
- Notwendig, weil Geräte in einem lokalen Netzwerk über MAC-Adressen kommunizieren, aber meist nur die IP-Adresse bekannt ist.

## Beispiel:
Ein Rechner kennt die IP `192.168.0.1`, braucht aber die dazugehörige **MAC-Adresse**, um Daten im LAN zu senden → ARP fragt diese ab.

---

## Befehl `arp -a`
- Zeigt den **ARP-Cache** des Rechners an.
- Liefert eine Liste bekannter **IP-Adressen** und deren zugehöriger **MAC-Adressen**, die kürzlich verwendet wurden.

### Beispielausgabe:
Interface: 192.168.0.10 --- 0x4
Internet Address Physical Address Type
192.168.0.1 00-1a-2b-3c-4d-5e dynamic
192.168.0.100 00-ff-ee-dd-cc-bb static

markdown
Kopieren
Bearbeiten

- **Type:** `dynamic` = durch ARP-Abfrage gelernt, `static` = manuell eingetragen

## 11. **Erklären Sie DNS (Funktion, Ablauf, Request, Response).**
## 12. **Erklären Sie DHCP (Funktion, Vorteil, Nachteil, Ablauf).**
## 13. **Wie arbeitet ein Switch und welche Arten gibt es?**
## 14. **Wie arbeitet ein Router? Zeichnen Sie das Routing-Diagramm.**  
## 15. **Erklären Sie den Weg eines IP-Paketes über 3 Router mit den IP-Adressen und MAC-Adressen (vereinfacht).**
## 16. **Wozu dient der Befehl:**
    ```
    ping, tracert, ipconfig -all, ipconfig -displaydns, ipconfig -flushdns, 
    ipconfig -release, ipconfig -renew, arp -a
    ```
    Und welche Ergebnisse werden angezeigt?
## 17. **Was machen NAT und PAT?**
## 18. **Nennen Sie 3 typische Routingprotokolle.**
## 19. **Sind die IP-Adressen 172.18.8.4/24 und 172.18.9.200/24 im gleichen Subnetz?**  
    192.168.5.70/26 und 192.168.5.90/26, ...
## 20. **Was ist VPN?**
## 21. **Nennen Sie die 6 Schutzziele der Daten- und Informationssicherheit und erklären Sie diese.**
## 22. **Nennen und erklären Sie 5 typische Bedrohungsszenarien.**
## 23. **Erklären Sie die symmetrische und asymmetrische Verschlüsselung mit einem Blockschaltbild. Nennen Sie typische Verfahren und die Vor- und Nachteile.**  
## 24. **Wie wird eine Digitale Signatur erstellt und überprüft?**

