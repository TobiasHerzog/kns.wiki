# KSN – 4. Test

## Beispiele für Testfragen

## 1. **Nennen und beschreiben Sie kurz die Layer des OSI 7-Schichtenmodells.**

#### Antwort:

#### OSI-7-Schichtenmodell (kurz erklärt)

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
## 4. **Was ist eine MAC-Adresse und wie ist diese aufgebaut? Geben Sie ein Beispiel für eine MAC-Adresse an.**  
## 5. **Erklären Sie das TCP (Eigenschaften, TCP-Header).**
## 6. **Erklären Sie den 3-Wege-Handshake bei TCP.**
## 7. **Erklären Sie das UDP (Eigenschaften, Anwendungen, UDP-Header).**
## 8. **Erklären Sie das IP Version 4 (Ziele, Funktionen, IP-Header).**
## 9. **Erklären Sie die Segmentierung von großen Daten und die Fragmentierung von Segmenten.**
## 10. **Wozu dient das ARP? Was liefert der Befehl arp -a?**  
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

