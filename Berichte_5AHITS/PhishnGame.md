# Unser ITSE Projekt: PhisnGame

1. Rubber Ducky: Bei der Benutzeranmeldung den Benutzer und das Passwort abfangen
2. Bei dem Benutzer anmelden und beim nächsten Anmelden ein Spiel für ein paar Minuten ausführen lassen




## Mimikatz im Proof-of-Concept zu Windows-Anmeldedaten

**Was ist Mimikatz?**
Mimikatz ist ein Open-Source-Tool mit dem man eine Windows Sicherheitslücke zeigen kann: Windows speichert Anmeldeinformationen (Passwörter, Hashes, Kerberos-Tickets) teilweise im Klartext im Arbeitsspeicher des Prozesses lsass.exe (Local Security Authority Subsystem Service).Mimikatz liest diesen Speicher aus und macht die dort liegenden Daten sichtbar.

Mimikatz ist heutzutage ein Standardwerkzeug in Penetrationstests, wird aber auch von Angreifern missbraucht. 
Es ist kein Virus, es verbreitet sich nicht selbst, installiert keine Hintertüren und greift nicht auf das Netzwerk zu. 
Es liest nur den lokalen Speicher des Rechners aus, auf dem es ausgeführt wird.


**Kernfunktion für unseren PoC:**

```privilege::debug``` – verschafft dem Tool Debug-Rechte (Voraussetzung für den Speicherzugriff).
```sekurlsa::logonpasswords``` – liest Anmeldedaten (Benutzername, Domäne, NTLM-Hash, teils Klartextpasswort) aus dem LSASS-Speicher.

**Versuch**

Ursprünglich war der Plan, Mimikatz auf einem Rubber Ducky auszuführen, nachdem man sich auf dem Rechner angemeldet hat. 


1. Mimikatz von der offiziellen GitHub-Seite heruntergeladen und entpacken. (https://github.com/gentilkiwi/mimikatz/releases)
2. Windows Defender erkannte das Tool sofort als „HackTool" und blockierte Download.
3. Windows Defender und den Browser SmartScreen ausschalten
4. zusätzlich Ordnerausschluss in den Defender-Einstellungen (da darf was "bösartiges" liegen)
5. Ausführung von Mimikatz.exe als Administrator auf dem Schulrechner (da konnte man sich Admin Rechte geben) 

*Testbefehle:*
```privilege::debug``` -> erfolgreich (Antwort = Privilege '20' OK).

```sekurlsa::logonpasswords``` -> schlug fehl (Antwort =  ERROR kuhl_m_sekurlsa_acquireLSA)

- Der Fehler *acquireLSA* bedeutet, dass Windows den Zugriff auf den LSASS-Speicher verweigert. 
- Ursache: LSA-Schutz (RunAsPPL) -> ab Windows 11 bei Neuinstallationen standardmäßig aktiv 
- kennzeichnet *lsass.exe* als geschützten Prozess, sogar mit Administratorrechte kann man den Speicher nicht auslesen
- es kann Credential Guard aktiv sein ->  Anmeldeinformationen werden in einer virtualisierten Umgebung isoliert und Auslesen von Klartextpasswörter vollständig verhindert

Ein Wechsel auf ältere Mimikatz-Versionen (2.1.1, 2.2.1) brachte keine Änderung. 

*Der Angriff ist an den Sicherheitsmechanismen von Windows 11 gescheitert.*

„Obwohl der Rubber Ducky in der Lage ist, in Sekunden Befehle einzutippen, und Mimikatz mit Administratorrechten gestartet werden konnte, hat Windows 11 durch den standardmäßig aktivierten LSA-Schutz den Zugriff auf den LSASS-Speicher blockiert. Allein physischer Zugriff und Administratorrechte reichen auf modernen Windows-Systemen nicht aus, um Anmeldedaten zu stehlen. Die mehrschichtigen Schutzmechanismen (LSA Protection, Credential Guard, Defender-Signaturen) haben den Angriff wirksam abgewehrt."

Wichtiger Hinweis für die Dokumentation: Der PoC zeigt nicht, dass Mimikatz „nicht funktioniert", sondern dass moderne Windows-Systeme wirksame Gegenmaßnahmen gegen Credential Dumping besitzen – vorausgesetzt, sie sind aktiviert und aktuell. Genau das ist die zentrale Erkenntnis für eine Cybersecurity-Arbeit.


Dieser Versuch zeigt nicht, dass Mimikatz nicht funktioniert, sondern dass die Sicherheitsmechanismen von Windows 11 stärker sind und es gute Gegenmaßnahmen gegen *Credential Dumping* gibt. Die mehrschichtigen Schutzmechanismen (LSA Protection, Credential Guard, Defender-Signaturen) haben den Versuch abgewehrt bzw. blockiert.

