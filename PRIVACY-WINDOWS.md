Datenschutzerklärung – KProtect für Windows
Stand: 28.12.2026
1. Verantwortlicher
Leo Karcher
Projekt: KProtect
E-Mail: kprotect.app@gmail.com
2. Zweck von KProtect
KProtect ist ein kostenloses Familienschutzprogramm für Windows. Es unterstützt Familien bei einer sicheren und bewussten Nutzung des Internets.
3. Lokale Datenverarbeitung
Für die Schutzfunktionen können insbesondere folgende Informationen lokal verarbeitet werden:
- Familien- und Schutzeinstellungen
- Familienschlüssel-Prüfdaten
- Individuelle Sperr- und Freigabelisten
- Internet-Zeitregeln
- Geräte- und Browserinformationen
- Schutzereignisse
Die Browserdatenverarbeitung wird in der [Datenschutzerklärung zum Browser-Schutz](PRIVACY.md) gesondert beschrieben.
4. Familienschlüssel und Sicherheit
Der Familienschlüssel dient dem Schutz der Familieneinstellungen und geschützten Bereiche vor unbefugtem Zugriff und Änderungen.

Zur Sicherheitsprüfung können fehlgeschlagene Anmeldeversuche und vorübergehende Sperrzeiten lokal verarbeitet werden.

Der Zugriff auf das Schutzprotokoll innerhalb der Anwendung erfolgt über den Familienschlüssel.
5. Google-Verbindung und E-Mail-Funktionen
KProtect ermöglicht die freiwillige Einrichtung einer Familien-E-Mail für die vorgesehenen E-Mail-Funktionen. Ab der Windows-Version 1.0.30 kann hierfür neben Google OAuth bei geeigneten Gmail-Konten auch eine Verbindung mittels App-Passwort verwendet werden.

Die E-Mail-Einrichtung kann auf den hierfür vorgesehenen Einrichtungsdialogen aufgeschoben werden. Ohne eingerichtete und funktionsfähige E-Mail-Verbindung stehen die davon abhängigen Funktionen, insbesondere die Wiederherstellung per E-Mail und E-Mail-Benachrichtigungen, nicht zur Verfügung.

Zu den E-Mail-Funktionen gehören insbesondere:
- Bestätigungs-E-Mails
- Wiederherstellungscodes
- Sicherheitsbenachrichtigungen
- Willkommensnachrichten
- Bestätigung einer Vertrauensperson und Nachrichten im Zusammenhang mit der eingerichteten Begleitung
- Freiwillige Gebetsanfragen an eine entsprechend bestätigte Vertrauensperson
- Optionale Schutzberichte an bestätigte Vertrauenspersonen
Die verbundenen E-Mail-Adressen, erforderlichen Autorisierungsdaten, Kontozuordnungen und Einstellungen zur E-Mail-Funktion werden lokal verarbeitet. Bei der Einrichtung von Vertrauenspersonen werden außerdem die hierfür erforderlichen Namen, E-Mail-Adressen, Bestätigungsinformationen und vereinbarten Optionen lokal verarbeitet.
5.1 Verbindung über Google OAuth
Bei der OAuth-Verbindung findet die Anmeldung bei Google statt. Google-Zugangstokens werden im hierfür vorgesehenen geschützten Windows-Speicher verschlüsselt abgelegt.

KProtect verwendet die Google-Berechtigungen gmail.send, openid und email zur Identifikation der verbundenen E-Mail-Adresse und zum Versand der vorgesehenen Nachrichten.

Bei dieser OAuth-Verbindung fordert KProtect keine Berechtigung zum Lesen vorhandener E-Mails im Gmail-Postfach an.

Google-Nutzerdaten werden durch KProtect nicht für Werbung verwendet oder verkauft. Die Verwendung von Daten aus Google-APIs erfolgt gemäß der Google API Services User Data Policy, einschließlich der Limited-Use-Anforderungen.

Die OAuth-Autorisierung kann über die Verbindungen des verbundenen Google-Kontos widerrufen werden.
5.2 Alternative Gmail-Verbindung über SMTP mit App-Passwort
Die SMTP-Verbindung ist eine freiwillige Übergangslösung für geeignete Gmail-Konten, bei denen die Bestätigung in zwei Schritten aktiviert ist und Google die Erstellung eines App-Passworts ermöglicht. Sie ist von der Google-OAuth-Verbindung getrennt. KProtect empfiehlt langfristig die OAuth-Verbindung und für die Übergangslösung möglichst ein separates Familien-E-Mail-Konto.

Für die SMTP-Einrichtung werden die Gmail-Adresse, ein von Google speziell für diesen Zweck erzeugtes App-Passwort sowie die erforderlichen Bestätigungs- und Kontozuordnungsdaten verarbeitet. Das normale Google-Kontopasswort wird von KProtect nicht benötigt und darf nicht eingegeben werden.

Ein App-Passwort ist technisch eine weitergehende Anmeldeberechtigung und nicht auf die OAuth-Berechtigung gmail.send beschränkt. KProtect setzt das App-Passwort ausschließlich zur Anmeldung beim Gmail-SMTP-Dienst für den vorgesehenen Nachrichtenversand ein. Über diesen Verbindungsweg ruft KProtect keine eingegangenen Gmail-Nachrichten ab.

Die Einrichtung erfordert die Eingabe des Familienschlüssels, die ausdrückliche Zustimmung zur Speicherung des App-Passworts und einen Bestätigungscode aus dem eigenen E-Mail-Postfach. Der für diese SMTP-Ersteinrichtung erzeugte Bestätigungscode ist zehn Minuten gültig. Neue Zugangsdaten bleiben bis zur erfolgreichen Bestätigung vorübergehend im Arbeitsspeicher und werden erst nach erfolgreicher Bestätigung dauerhaft gespeichert.

Das App-Passwort und die zugehörigen Kontodaten werden im geschützten Windows-Dienst mit der Windows-Datenschutzschnittstelle DPAPI maschinengebunden verschlüsselt gespeichert. Der verwendete lokale Speicher ist durch Windows-Zugriffsrechte auf das System und lokale Administratoren beschränkt. Die Verschlüsselung bietet keinen Schutz vor einem vollständig kompromittierten System oder Personen mit entsprechenden Administratorrechten.

Der Versand erfolgt über eine TLS-verschlüsselte Verbindung zum Gmail-SMTP-Dienst (smtp.gmail.com, Port 587, STARTTLS) mit Zertifikatsprüfung. Ein unverschlüsselter Ausweichversand ist für diesen Verbindungsweg nicht vorgesehen. Bei einem Versandfehler wechselt KProtect nicht automatisch auf ein anderes E-Mail-Konto oder auf OAuth.

Google-App-Passwörter können jederzeit unter Google-App-Passwörter widerrufen werden. Google kann App-Passwörter auch selbst ungültig machen, zum Beispiel wenn das Google-Kontopasswort geändert wird. Danach kann der E-Mail-Versand fehlschlagen, bis eine gültige Verbindung eingerichtet wurde.

Weitere Informationen: Google-Hilfe zu App-Passwörtern.
5.3 Nachrichtenversand und Empfänger
Beim gewählten Nachrichtenversand werden die dafür notwendigen Absender- und Empfängeradressen, Anmeldedaten beziehungsweise Autorisierungsinformationen, Nachrichteninhalte und technisch erforderlichen Verbindungsdaten an Google übermittelt. Die jeweiligen Nachrichteninhalte und Absenderinformationen werden an die vorgesehenen Empfänger übermittelt. Bestätigungscodes und Wiederherstellungscodes können Teil der jeweiligen Nachricht sein.

Die E-Mail-Dienste von Google sowie die Dienste der Empfänger können die Nachrichten und zugehörigen Verbindungsdaten unabhängig vom lokalen KProtect-Speicher verarbeiten und speichern. Die Verarbeitung durch Google wird in den Datenschutzinformationen von Google beschrieben, einschließlich der Informationen zur Verarbeitung in verschiedenen Ländern und zu internationalen Datenübermittlungen.

Sofern die optionale Schutzberichtsfunktion aktiviert wurde, können nach Bestätigung durch die Vertrauensperson zusammengefasste Anzahlen blockierter Schutzereignisse und erfasster Schutzunterbrechungen an diese übermittelt werden.

Die Schutzberichte berücksichtigen die lokal verfügbaren Ereignisse der vergangenen drei Tage im jeweils vereinbarten Berichtszeitraum.

In diesen Schutzberichten werden keine Webseitenadressen, Browsernamen, Geräteinformationen oder einzelnen Schutzereignisse weitergegeben.

Eine Gebetsanfrage wird nur für die entsprechend eingerichtete freiwillige Begleitung versandt. Sie kann Rückschlüsse auf religiöse Überzeugungen zulassen. Die Nutzung dieser Funktion ist nicht Voraussetzung für die allgemeinen Schutzfunktionen. Die Familie kann die Begleitung beenden und die Vertrauensperson auf ihren Wunsch aus der Einrichtung entfernen.

Eine neue SMTP-Kontoverbindung erhält eine eigene Kontozuordnung. Alte kontogebundene Zustimmungen oder Bestätigungscodes werden nicht automatisch auf das neue SMTP-Konto übertragen. Vorhandene Vertrauenspersonen und Einwilligungen für kontogebundene Benachrichtigungen müssen gegebenenfalls neu bestätigt werden.

Weitere Informationen:
- Google API Services User Data Policy
- Datenschutzerklärung von Google
- Google: Grundlagen für Datenübermittlungen
6. Schutzprotokoll und Speicherdauer
Das lokale Schutzprotokoll berücksichtigt Schutzereignisse der vergangenen 60 Tage.

Ab der Windows-Version 1.0.18 werden neue Schutzprotokolle lokal durch den Windows-Dienst verschlüsselt gespeichert.

Hierfür wird die Windows-eigene Datenschutzschnittstelle DPAPI verwendet.

Vollständig abgelaufene Tagesdateien werden bei der regelmäßigen automatischen Bereinigung durch den Windows-Dienst gelöscht.

Bei einem Update können bestehende unverschlüsselte Protokolldateien nach Zustimmung verschlüsselt übernommen werden.

Bis zur erfolgreichen Übernahme bleiben ältere Protokolldateien unverschlüsselt. Die automatische Bereinigung der neuen Version erfasst noch nicht übernommene alte Dateien nicht.

Zur technischen Überprüfung der Browserverbindung übermittelt die Erweiterung regelmäßig ein Lebenszeichen mit dem Browsertyp an das lokal installierte KProtect-Windows-Programm.

Ab der Windows-Version 1.0.19 dient dieses Lebenszeichen ausschließlich der Bestätigung der lokalen Browserverbindung und wird nicht mehr dauerhaft gespeichert.

Ältere Windows-Versionen können den Browsertyp und den Zeitpunkt des letzten Lebenszeichens lokal unverschlüsselt speichern.

Vorhandene technische Statusdateien werden bei einer erneuten Browserverbindung nach Möglichkeit bereinigt.

Das Lebenszeichen enthält keine aufgerufenen Webseiten oder Domainnamen.

Andere lokale Familien- und Schutzeinstellungen können gespeichert bleiben, solange sie für die eingerichteten Funktionen benötigt werden.

Bei Aktualisierungen und Deinstallationen können lokale Einstellungen erhalten bleiben.

Die SMTP-Kontodaten bleiben für den vorgesehenen automatischen E-Mail-Versand verschlüsselt gespeichert, bis sie durch eine neu bestätigte SMTP-Verbindung ersetzt, beim erfolgreichen Wechsel zu OAuth entfernt oder anderweitig gelöscht werden. Beim Wechsel von OAuth zu SMTP kann der bisherige geschützte OAuth-Datensatz lokal gespeichert bleiben, wird während der aktiven SMTP-Verbindung jedoch nicht für den Versand verwendet.

Die Google-OAuth-Autorisierung und das App-Passwort können unabhängig voneinander wie in Abschnitt 5 beschrieben bei Google widerrufen werden. Wird eine gespeicherte Berechtigung bei Google widerrufen, bedeutet dies nicht zwangsläufig eine sofortige Löschung des lokal gespeicherten Datensatzes. Für Fragen zur Entfernung verbleibender lokaler Daten steht die Kontaktadresse in Abschnitt 11 zur Verfügung. Beim Wechsel der Versandmethode wird empfohlen, die nicht mehr benötigte Berechtigung bei Google zu widerrufen.

Bereits versandte E-Mails und Nachrichtenkopien in Postfächern werden durch einen Wechsel, Widerruf oder die Deinstallation von KProtect nicht automatisch gelöscht. Für deren Verwaltung gelten die Einstellungen und Datenschutzinformationen der beteiligten E-Mail-Dienste.
7. Updates und externe Dienste
KProtect kann Schutzlisten und Softwareaktualisierungen über das Internet beziehen.

GitHub dient der Bereitstellung von Software, Schutzlisten und Aktualisierungen.

Bei diesen Verbindungen können technisch notwendige Verbindungsdaten wie die IP-Adresse durch die jeweiligen Anbieter verarbeitet werden.

Für externe Dienste gelten deren eigene Datenschutzinformationen.
8. Familien und Kinder
KProtect ist für eine verantwortungsvolle Nutzung innerhalb von Familien vorgesehen.

Eltern und Erziehungsberechtigte sollen Kinder altersgerecht über den eingesetzten Schutz und die lokale Protokollierung informieren.

KProtect ersetzt nicht die persönliche Begleitung durch Eltern.
9. Rechtsgrundlagen
Soweit die DSGVO anwendbar ist, kommen abhängig von der jeweiligen Verarbeitung insbesondere folgende Rechtsgrundlagen in Betracht:
- Art. 6 Abs. 1 lit. b DSGVO zur Bereitstellung ausdrücklich angeforderter Funktionen.
- Art. 6 Abs. 1 lit. f DSGVO zum Schutz der Sicherheit und Funktionsfähigkeit.
- Art. 6 Abs. 1 lit. a DSGVO bei Verarbeitung auf Grundlage einer wirksamen Einwilligung.
Bei freiwilligen Zusatzfunktionen, die eine Einwilligung voraussetzen, kann eine erteilte Einwilligung mit Wirkung für die Zukunft widerrufen werden. Die Rechtmäßigkeit der Verarbeitung bis zum Widerruf bleibt unberührt.
10. Rechte betroffener Personen
Soweit die gesetzlichen Voraussetzungen vorliegen, bestehen insbesondere Rechte auf Auskunft, Berichtigung, Löschung, Einschränkung, Datenübertragbarkeit und Widerspruch.

Erteilte Einwilligungen können mit Wirkung für die Zukunft widerrufen werden.

Es besteht außerdem ein Beschwerderecht bei einer zuständigen Datenschutzaufsichtsbehörde.
11. Kontakt
Bei Fragen zum Datenschutz könnt ihr euch an folgende Adresse wenden:

kprotect.app@gmail.com
12. Änderungen
Diese Datenschutzerklärung wird bei relevanten Änderungen der Funktionen oder Datenverarbeitung aktualisiert.
