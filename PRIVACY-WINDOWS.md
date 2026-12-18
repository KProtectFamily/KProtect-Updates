# Datenschutzerklärung – KProtect für Windows

Stand: 18.12.2026

## 1. Verantwortlicher

Leonid Karcher  
Projekt: KProtect  
E-Mail: kprotect.app@gmail.com

## 2. Zweck von KProtect

KProtect ist ein kostenloses Familienschutzprogramm
für Windows. Es unterstützt Familien bei einer
sicheren und bewussten Nutzung des Internets.

## 3. Lokale Datenverarbeitung

Für die Schutzfunktionen können insbesondere
folgende Informationen lokal verarbeitet werden:

- Familien- und Schutzeinstellungen
- Familienschlüssel-Prüfdaten
- Individuelle Sperr- und Freigabelisten
- Internet-Zeitregeln
- Geräte- und Browserinformationen
- Schutzereignisse

Die Browserdatenverarbeitung wird in der
[Datenschutzerklärung zum Browser-Schutz](PRIVACY.md)
gesondert beschrieben.

## 4. Familienschlüssel und Sicherheit

Der Familienschlüssel dient dem Schutz der
Familieneinstellungen und geschützten Bereiche
vor unbefugtem Zugriff und Änderungen.

Zur Sicherheitsprüfung können fehlgeschlagene
Anmeldeversuche und vorübergehende Sperrzeiten
lokal verarbeitet werden.

Der Zugriff auf das Schutzprotokoll innerhalb
der Anwendung erfolgt über den Familienschlüssel.

## 5. Google-Verbindung und E-Mail-Funktionen

KProtect ermöglicht die optionale Verbindung mit
einem Google-Konto für E-Mail-Funktionen.

Hierzu gehören insbesondere:

- Bestätigungs-E-Mails
- Wiederherstellungscodes
- Sicherheitsbenachrichtigungen
- Willkommensnachrichten
- Optionale Schutzberichte an bestätigte
  Vertrauenspersonen

Die verbundenen E-Mail-Adressen und erforderlichen
Autorisierungsdaten werden lokal verarbeitet.

Google-Zugangstokens werden im hierfür vorgesehenen
geschützten Windows-Speicher verschlüsselt abgelegt.

KProtect verwendet die Google-Berechtigungen
gmail.send, openid und email zur Identifikation
der verbundenen E-Mail-Adresse und zum Versand
der vorgesehenen Nachrichten.

KProtect fordert keinen Lesezugriff auf bestehende
E-Mails im Gmail-Postfach an.

Beim Nachrichtenversand werden die dafür notwendigen
Daten an Google und die vorgesehenen Empfänger
übermittelt.

Sofern die optionale Schutzberichtsfunktion
aktiviert wurde, können zusammengefasste Anzahlen
blockierter Schutzereignisse und erfasster
Schutzunterbrechungen an eine bestätigte
Vertrauensperson übermittelt werden.

Die Schutzberichte berücksichtigen die lokal
verfügbaren Ereignisse der vergangenen drei Tage
im jeweils vereinbarten Berichtszeitraum.

Dabei werden keine Webseitenadressen, Browsernamen,
Geräteinformationen oder einzelnen Schutzereignisse
weitergegeben.

Google-Nutzerdaten werden nicht für Werbung
verwendet oder verkauft.

Die Verwendung von Daten aus Google-APIs erfolgt
gemäß der Google API Services User Data Policy,
einschließlich der Limited-Use-Anforderungen.

Weitere Informationen:

https://developers.google.com/terms/api-services-user-data-policy

https://policies.google.com/privacy?hl=de

## 6. Schutzprotokoll und Speicherdauer

Das lokale Schutzprotokoll berücksichtigt
Schutzereignisse der vergangenen 60 Tage.

Ab der Windows-Version 1.0.18 werden neue
Schutzprotokolle lokal durch den Windows-Dienst
verschlüsselt gespeichert.

Hierfür wird die Windows-eigene
Datenschutzschnittstelle DPAPI verwendet.

Vollständig abgelaufene Tagesdateien werden
bei der regelmäßigen automatischen Bereinigung
durch den Windows-Dienst gelöscht.

Bei einem Update können bestehende unverschlüsselte
Protokolldateien nach Zustimmung verschlüsselt
übernommen werden.

Bis zur erfolgreichen Übernahme bleiben ältere
Protokolldateien unverschlüsselt. Die automatische
Bereinigung der neuen Version erfasst noch nicht
übernommene alte Dateien nicht.

Zur technischen Überprüfung der Browserverbindung
übermittelt die Erweiterung regelmäßig ein
Lebenszeichen mit dem Browsertyp an das lokal
installierte KProtect-Windows-Programm.

Ab der Windows-Version 1.0.19 dient dieses
Lebenszeichen ausschließlich der Bestätigung
der lokalen Browserverbindung und wird nicht
mehr dauerhaft gespeichert.

Ältere Windows-Versionen können den Browsertyp
und den Zeitpunkt des letzten Lebenszeichens
lokal unverschlüsselt speichern.

Vorhandene technische Statusdateien werden bei
einer erneuten Browserverbindung nach Möglichkeit
bereinigt.

Das Lebenszeichen enthält keine aufgerufenen
Webseiten oder Domainnamen.

Andere lokale Familien- und Schutzeinstellungen
können gespeichert bleiben, solange sie für die
eingerichteten Funktionen benötigt werden.

Bei Aktualisierungen und Deinstallationen können
lokale Einstellungen erhalten bleiben.

Die Google-Autorisierung kann über die
Sicherheitseinstellungen des verbundenen
Google-Kontos widerrufen werden.

## 7. Updates und externe Dienste

KProtect kann Schutzlisten und
Softwareaktualisierungen über das Internet beziehen.

GitHub dient der Bereitstellung von Software,
Schutzlisten und Aktualisierungen.

Bei diesen Verbindungen können technisch notwendige
Verbindungsdaten wie die IP-Adresse durch die
jeweiligen Anbieter verarbeitet werden.

Für externe Dienste gelten deren eigene
Datenschutzinformationen.

## 8. Familien und Kinder

KProtect ist für eine verantwortungsvolle Nutzung
innerhalb von Familien vorgesehen.

Eltern und Erziehungsberechtigte sollen Kinder
altersgerecht über den eingesetzten Schutz und
die lokale Protokollierung informieren.

KProtect ersetzt nicht die persönliche Begleitung
durch Eltern.

## 9. Rechtsgrundlagen

Soweit die DSGVO anwendbar ist, kommen abhängig
von der jeweiligen Verarbeitung insbesondere
folgende Rechtsgrundlagen in Betracht:

- Art. 6 Abs. 1 lit. b DSGVO zur Bereitstellung
  ausdrücklich angeforderter Funktionen.
- Art. 6 Abs. 1 lit. f DSGVO zum Schutz der
  Sicherheit und Funktionsfähigkeit.
- Art. 6 Abs. 1 lit. a DSGVO bei Verarbeitung
  auf Grundlage einer wirksamen Einwilligung.

## 10. Rechte betroffener Personen

Soweit die gesetzlichen Voraussetzungen vorliegen,
bestehen insbesondere Rechte auf Auskunft,
Berichtigung, Löschung, Einschränkung,
Datenübertragbarkeit und Widerspruch.

Erteilte Einwilligungen können mit Wirkung
für die Zukunft widerrufen werden.

Es besteht außerdem ein Beschwerderecht bei
einer zuständigen Datenschutzaufsichtsbehörde.

## 11. Kontakt

Bei Fragen zum Datenschutz könnt ihr euch
an folgende Adresse wenden:

kprotect.app@gmail.com

## 12. Änderungen

Diese Datenschutzerklärung wird bei relevanten
Änderungen der Funktionen oder Datenverarbeitung
aktualisiert.
