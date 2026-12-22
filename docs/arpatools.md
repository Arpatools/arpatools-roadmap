# Dokumentation arpaTools

## Einleitung

arpaTools ist eine Windows-Anwendung, die Ihre JTL-Wawi mit externen Diensten und Marktplätzen
verbindet. Statt einer einzelnen Anwendung erhalten Sie einen Client, in dem einzelne Apps
(Module) einzeln lizenziert und geöffnet werden, zum Beispiel Jobby, Sammelrechnung, ProviMate,
Retourenportal, Netstock, SellerLogic oder SmartSupply. Jede App hat ihre eigene Dokumentation; dieser
Text beschreibt, was allen gemeinsam ist: Programmstart, Profile, Datenbankverbindung, Lizenz und die
Grundeinstellungen.

## Systemvoraussetzungen

arpaTools läuft unter Windows und benötigt die **.NET Desktop Runtime 10.0** von Microsoft.
Diese ist auf vielen Rechnern bereits vorhanden. Fehlt sie, meldet das Setup das beim
Installieren und bietet Ihnen an, die Downloadseite direkt zu öffnen. Installieren Sie die
Runtime dann und starten Sie das Setup erneut.

Auf der Downloadseite <https://dotnet.microsoft.com/download/dotnet/10.0> stehen mehrere
Pakete nebeneinander. Sie brauchen **.NET Desktop Runtime**, in der Regel die Ausgabe für
x64. Die daneben angebotene „.NET Runtime" allein genügt nicht.

Sie brauchen die Runtime einmal je Rechner, nicht bei jedem Update von arpaTools.

arpaTools legt Profile und Einstellungen für alle Windows-Benutzer des Rechners gemeinsam im Ordner
`C:\ProgramData\arpaTools` ab. Damit jeder von ihnen, etwa auf einem Terminalserver, die
Nutzungsbedingungen bestätigen und Einstellungen speichern kann, gibt das Setup allen Benutzern das
Recht, die Dateien in diesem Ordner zu überschreiben. Löschen dürfen sie dort weiterhin nur, was sie
selbst angelegt haben. Das geschieht bei jeder Installation und bei jedem Update, Sie müssen dafür
nichts einrichten.

## Erstmaliger Start

Beim ersten Start zeigt arpaTools die Endbenutzer-Lizenzvereinbarung (EULA). Erst wenn Sie die
Checkbox **Ich akzeptiere die Nutzungsbedingungen** setzen und speichern, lässt sich arpaTools nutzen.

Sind auf Ihrem Rechner mehrere Profile eingerichtet, fragt arpaTools beim Start, mit welchem Profil Sie
arbeiten möchten. Ein Profil bündelt Datenbankverbindung, Lizenz und alle Einstellungen; mit nur einem
Profil entfällt diese Abfrage und arpaTools startet direkt damit.

## Startseite

Nach dem Start zeigt arpaTools die Startseite mit zwei Bereichen:

- **Meine Module:** die für Ihr Profil lizenzierten Apps, mit Tarif und Lizenzstatus (z. B.
  „Aktuell"). Über den Knopf **Öffnen** wechseln Sie in die App.
- **Verfügbare Module:** Apps, die Sie noch nicht lizenziert haben, mit einer kurzen Beschreibung.
  **Informieren** und **Lizenz buchen** öffnen die passende Seite zur App auf arpatools.com in Ihrem
  Browser.

![Startseite von arpaTools. Links die Seitenleiste mit den lizenzierten Apps, oben rechts der Bereich Meine Module mit Tarif, Lizenzstatus und Öffnen-Knopf je Zeile, darunter Verfügbare Module als Kacheln mit Beschreibung, Informieren-Link und Lizenz buchen-Knopf.](bilder/arpatools-start.png)

Links steht die Seitenleiste mit allen lizenzierten Apps; Apps mit mehreren Bereichen (z. B. Jobby,
ProviMate) lassen sich dort aufklappen. Unten in der Seitenleiste liegen die app-übergreifenden
Einstellungen: FTP-Server, Profil, Datenbank, Lizenz, Einstellungen und Anwendungsprotokoll - dazu die
Links Änderungsverlauf und Download.

## Profile verwalten

Über **Profil** in der Seitenleiste öffnen Sie die Profilverwaltung. Sie zeigt alle auf diesem Rechner
eingerichteten Profile mit Id und Name.

- **Hinzufügen:** legt ein neues, leeres Profil an.
- **Löschen:** entfernt das gewählte Profil unwiderruflich, inklusive seiner Konfiguration und der
  [Laufordner](/doku/jobby#laufordner) seiner Jobs. Läuft gerade ein Job dieses Profils oder ist eine Datei in
  einem seiner Laufordner geöffnet, bricht arpaTools das Löschen ab, und das Profil bleibt erhalten. Versuchen
  Sie es noch einmal, wenn der Job fertig ist.
- **Profil wechseln:** startet arpaTools neu und meldet es im gewählten Profil an. Ein Wechsel im
  laufenden Programm ist nicht möglich, deshalb die Bestätigungsfrage und der Neustart. Ein gerade erst
  angelegtes, aber noch nicht gespeichertes Profil lässt sich nicht direkt anwählen - erst speichern,
  dann wechseln.

## Datenbankverbindung

Über **Datenbank** in der Seitenleiste hinterlegen Sie die Verbindung zu Ihrer JTL-Wawi-Datenbank:
Server, Benutzername, Passwort und die Datenbank selbst. Mit dem Knopf neben dem Datenbankfeld laden
Sie die auf dem Server verfügbaren Datenbanken neu, um die richtige aus der Liste zu wählen.

## Lizenz

Über **Lizenz** in der Seitenleiste hinterlegen Sie die E-Mail-Adresse und den Lizenzschlüssel, mit
denen arpaTools Ihre gebuchten Apps beim Lizenzserver prüft. Einzelne Apps zusätzlich buchen können Sie
direkt über die Kacheln im Bereich **Verfügbare Module** auf der Startseite.

## Nutzungskennzahlen

Bei jeder Lizenzprüfung übermittelt arpaTools zusätzlich Nutzungskennzahlen aus Ihren Apps: wie
viele Jobs, Provisionsregeln oder ähnliche Datensätze angelegt sind, wie oft sie zuletzt genutzt
wurden, und welche Einstellungen Sie aktiviert haben. Diese Zahlen zeigen uns, welche Funktionen
tatsächlich gebraucht werden, und fließen in die Weiterentwicklung von arpaTools ein. Die
Übermittlung erfolgt höchstens einmal täglich je Profil, zusammen mit der Lizenzprüfung. Übertragen
werden ausschließlich Zahlen und Zeitpunkte - niemals Job-, Kunden-, Artikel- oder Regelnamen oder
sonstige Inhalte aus Ihren Daten.

## Einstellungen und Anwendungsprotokoll

Über **Einstellungen** in der Seitenleiste legen Sie die **Protokollierungsstufe** fest, also wie
ausführlich arpaTools mitschreibt. Von dort öffnen Sie mit einem Knopf direkt das
**Anwendungsprotokoll**, dieselbe Ansicht wie unter dem gleichnamigen Seitenleisten-Eintrag. Dort finden
Sie den Verlauf der Programmereignisse, hilfreich bei der Fehlersuche gemeinsam mit dem Support.

In der neuen Oberfläche legen Sie in den Einstellungen im Reiter **Zugriffsschutz** außerdem fest, welche
Bereiche sich erst nach einer Anmeldung mit JTL-Wawi-Zugangsdaten öffnen und wer hinein darf (siehe
[Zugriffsschutz](/doku/zugriffsschutz)).

**Aufbewahrung im Anwendungsprotokoll**

Im **Anwendungsprotokoll** der neuen Oberfläche öffnen Sie mit dem Knopf **Einstellungen** oben im Kopf den Bereich
für die Aufbewahrung (die klassische Oberfläche hat ihn nicht). **Zurück zum Protokoll** bringt Sie zur Liste zurück.
Die Meldungen und ihr CSV-Export haben eine Spalte **Lauf** mit der Nummer des Laufs, in dem die Meldung entstand.

**Läufe.** Ein **Lauf** ist ein einzelner Start eines Jobs oder einer Funktion in einem Modul (siehe „Was arpaTools
aufzeichnet“ weiter unten). Zu jedem Lauf hält arpaTools fest, wann er begann und
endete, wie er ausging und welche Aktionen beteiligt waren. Das ist der **Eintrag** des Laufs. Seine Nummer steht im
Fehlerfenster (siehe unten). Dazu legt arpaTools auf dem Computer, auf dem der Job gelaufen ist, einen **Laufordner**
an, mit den Dateien, die die Aktionen des Jobs bekommen haben (Größengrenze, Platzbedarf und Rechte: [Laufordner](/doku/jobby#laufordner)).
Läufe von vor dem Update hat arpaTools nicht aufgezeichnet.

- **Erfolgreiche Läufe speichern** und **Fehlgeschlagene Läufe speichern:** Ist ein Schalter aus, bleibt von dieser
  Art Lauf weder ein Eintrag noch ein Laufordner zurück. Beide sind standardmäßig an.
- **Verlaufseintrag … aufbewahren (Tage)** und **Laufordner … aufbewahren (Tage):** getrennt für erfolgreiche und
  fehlgeschlagene Läufe. Erlaubt sind 1 bis 3650 Tage. Bei einem falschen Wert nennt arpaTools den Bereich, und
  **Speichern** bleibt aus. Standard: Eintrag 30 Tage (erfolgreich) und 90 Tage (fehlgeschlagen), Laufordner jeweils
  7 Tage.

Abgelaufenes räumt arpaTools bei jedem Start auf und regelmäßig durch den arpaTools-Dienst, falls Sie ihn eingerichtet
haben (siehe [Dienst](/doku/jobby#dienst)).

**Was arpaTools aufzeichnet.** Neben den Jobs zeichnet arpaTools auch Funktionen auf, die Sie direkt in einem Modul
starten. Für sie gelten dieselben Schalter und Fristen.

- **Jobs in Jobby**, gleich ob Sie sie von Hand starten, der arpaTools-Dienst sie nach Zeitplan ausführt oder ein Aufruf
  über die Kommandozeile. Enthält ein Job eine Aktion von Netstock, SellerLogic, Sammelrechnung oder ProviMate, gehört
  sie zum Lauf dieses Jobs und ist kein zweiter Lauf.
- **Funktionen aus der Modulansicht:** in Netstock das Senden und das Holen der Bestellvorschläge, in SellerLogic das
  Senden, in der Sammelrechnung das Erstellen der Rechnungen, in ProviMate das Erzeugen von Gutschriften
  und Abrechnungsberichten aus einer Abrechnung und in SmartSupply der **Import**.
  Jeder Start ist ein eigener Lauf, in der klassischen wie in der neuen Oberfläche.
- **Einen Laufordner** bekommen nur Läufe mit eigenen Dateien: Jobs, Netstock (die gesendeten Dateien und die Bestellvorschläge,
  die arpaTools in die Einkaufsliste oder als Lieferantenbestellung übernimmt) und SellerLogic (beim Weg über FTP die
  gesendete Datei und, wenn es welche gab, eine Liste der Artikel mit Problemen). Lädt Netstock die Bestellvorschläge nur
  in einen Ordner herunter, liegt die Datei dort.
  Sammelrechnung, ProviMate und SmartSupply speichern ihre Dateien wie bisher in den Ordnern, die Sie eingestellt haben. Der Lauf vermerkt
  nur, welche Datei wo liegt.

**Meldungen.** Unter **Meldungen aufbewahren (Tage)** legen Sie fest, wie lange die Meldungen des Anwendungsprotokolls
bleiben. Ältere löscht arpaTools beim nächsten Start. **0** schaltet das Löschen aus. Standard sind 30 Tage. Das Feld
stand früher im Bildschirm **Einstellungen**.

**Was gilt wo:** Die Einstellungen zu Läufen und Laufordnern gelten an allen Arbeitsplätzen, die dieselbe Datenbank
nutzen. Die Frist für die Meldungen gilt nur an diesem Computer und für das gewählte Profil. **Speichern** übernimmt
beides.

**Wichtig: Laufordner enthalten Daten Ihrer Kunden.** Jeder Benutzer dieses Computers darf sie lesen und nach dem Lauf
auch ändern und löschen (Einzelheiten unter [Laufordner](/doku/jobby#laufordner)). Wählen Sie die Frist für Laufordner
deshalb nicht länger als nötig. Sie liegen unter `%ProgramData%\arpaTools\arpaTools\<Profil>\Läufe`.

**Das Fenster bei einem Fehler.** Scheitert ein Job, den Sie in arpaTools starten, erscheint ein Fenster mit dem Grund,
dem **Fehlercode** und der **Laufnummer**, zum Beispiel „Lauf 12345“. Bekannte Fehler haben einen Code wie
`JOB-FTP-001` mit einem kurzen Hilfetext, alle anderen einen Code, der mit `ERR-` beginnt. Was die Codes bedeuten und
was Sie prüfen können, steht unter Fehlercodes. Auf die Frage, ob Sie
die Angaben kopieren möchten, legt **Ja** beides in die Zwischenablage, damit Sie es dem Support nennen können. Konnte
kein Lauf angelegt werden, etwa weil die Datenbank nicht erreichbar war, steht nur der Code da.

## FTP-Zugang anlegen

Einige Apps tauschen Dateien über einen FTP-Server aus, zum Beispiel Netstock, das Retourenportal oder
ein Jobby-Job, der die Bestandsliste eines Lieferanten abholt. Den Zugang dazu legen Sie einmal
zentral unter **Verbindungen** an. Danach steht er jeder App und jedem Job zur Auswahl, und Sie wählen
ihn dort nur noch aus.

Halten Sie dafür die Zugangsdaten bereit, die Sie vom Betreiber des Servers bekommen haben: Server,
Port, Benutzername, Passwort und die Angabe, ob FTP oder SFTP verwendet wird. Für Netstock erhalten
Sie diese Daten von Netstock.

![Bildschirm Verbindungen mit den Registerkarten FTP-Server, E-Mail-Konten, Drittanbieter-Konten und Datenbanken. Die Registerkarte FTP-Server ist gewählt, oben rechts steht die Schaltfläche Server hinzufügen. Markiert ① Registerkarte FTP-Server, ② Server hinzufügen und ③ Laden.](bilder/jobby-verbindungen.png)

1. Klicken Sie unten in der Seitenleiste auf **Verbindungen**. Der Bildschirm öffnet sich mit der
   Registerkarte **FTP-Server** ①.
2. Klicken Sie oben rechts auf **Server hinzufügen** ②. Rechts öffnet sich der Bereich
   **Serverdaten**.
3. Füllen Sie die Felder aus:
   - **Bezeichnung:** ein Name, an dem Sie den Zugang später wiedererkennen, etwa „Netstock". Unter
     diesem Namen erscheint er in den Auswahllisten der Apps und Jobs. Vergeben Sie jeden Namen nur
     einmal, sonst lassen sich zwei Zugänge in der Auswahl nicht auseinanderhalten.
   - **Protokoll:** **FTP - File Transfer Protocol** oder **SFTP - SSH File Transfer Protocol**, so wie
     es Ihnen der Betreiber genannt hat. Ein neuer Zugang steht auf FTP.
   - **Verschlüsselung:** nur bei FTP, SFTP bringt seine eigene Verschlüsselung mit. Belassen Sie das
     Feld auf **Automatisch**, wenn Ihnen der Betreiber nichts anderes nennt: arpaTools probiert die
     Varianten dann selbst durch, so wie bisher. Schreibt der Betreiber eine bestimmte Art vor, wählen
     Sie sie hier: **Keine** (unverschlüsselt), **Explizit (FTPES)**, das sich üblicherweise über Port
     21 verbindet und dann auf eine verschlüsselte Verbindung umschaltet, oder **Implizit (FTPS)**, das
     von Anfang an verschlüsselt, üblicherweise über Port 990.
   - **Server:** nur der Name oder die Adresse des Servers, zum Beispiel `ftp.example.com`, ohne
     vorangestelltes `ftp://` oder `sftp://`.
   - **Port:** der Port aus Ihren Zugangsdaten. Das Feld steht bei einem neuen Zugang auf 0 und passt
     sich nicht von selbst an das Protokoll an. Üblich sind 21 für FTP und 22 für SFTP.
   - **Benutzername** und **Passwort:** aus Ihren Zugangsdaten.
   - **Relativer Pfad:** optional ein Unterverzeichnis auf dem Server. Meist bleibt das Feld leer,
     denn ein Job kann den Pfad je Aktion selbst angeben.
4. Klicken Sie auf **Prüfen**. arpaTools meldet sich mit den eingetragenen Werten am Server an, auch
   wenn sie noch nicht gespeichert sind. Klappt es, erscheint „Verbindung zum FTP-Server erfolgreich."
   Andernfalls nennt die Meldung den Grund, etwa eine abgelehnte Anmeldung (dann Benutzername und
   Passwort prüfen), einen Server, der über den angegebenen Port nicht erreichbar ist, oder ein
   Verzeichnis, das es auf dem Server nicht gibt. Darunter steht die Meldung des Servers im Wortlaut,
   die hilft, falls Sie beim Betreiber nachfragen.

   Besteht das Zertifikat des Servers die Prüfung nicht, etwa weil es selbst ausgestellt ist, fragt
   arpaTools nach, ob Sie es annehmen wollen. Verlässlich kommt diese Nachfrage nur bei **Explizit
   (FTPES)** oder **Implizit (FTPS)**: Bei **Automatisch** weicht arpaTools auf eine unverschlüsselte
   Verbindung aus, wenn der Server sie zulässt, und die Prüfung gelingt ohne Nachfrage. Soll die
   Verbindung sicher verschlüsselt sein, wählen Sie deshalb die Art, die der Betreiber nennt. Die
   Nachfrage nennt Aussteller, Gültigkeit und den Fingerabdruck (SHA-256). Nehmen Sie das Zertifikat
   nur an, wenn dieser Fingerabdruck mit dem übereinstimmt, den Ihnen der Betreiber nennt. arpaTools
   führt die Prüfung dann sofort noch einmal aus und akzeptiert ab jetzt dieses Zertifikat; jedes
   andere, das die Prüfung nicht besteht, lehnt es weiterhin ab. Unter den Feldern steht danach
   „Angenommenes Zertifikat (SHA-256)" mit dem Fingerabdruck. Tauscht der Betreiber sein Zertifikat
   gegen eines aus, das die Prüfung wieder nicht besteht, klicken Sie auf **Zertifikat vergessen** und
   prüfen erneut. Gespeichert wird das angenommene
   Zertifikat erst mit **Speichern**; **Abbrechen** verwirft es.
5. Klicken Sie auf **Speichern**. Der Bereich schließt sich, und der neue Zugang steht markiert in der
   Liste.

**Prüfen** und **Speichern** lassen sich erst anklicken, wenn Bezeichnung, Server, Benutzername und
Passwort ausgefüllt sind. **Abbrechen** verwirft die Eingaben.

Die Liste zeigt je Zugang **Bezeichnung**, **Adresse** und unter **Verwendet von**, welche Jobs und
Apps ihn nutzen. Über den Stift am Zeilenende bearbeiten Sie einen Zugang, **Laden** ③ liest die Liste
neu ein. Löschen lässt sich ein Zugang erst, wenn kein Modul und kein Job ihn mehr verwendet.

**Den Zugang verwenden.** Mit dem Speichern ist der Zugang angelegt, aber noch mit nichts verknüpft.
Wählen Sie ihn anschließend dort aus, wo er gebraucht wird, zum Beispiel in den Netstock-Einstellungen
unter **FTP-Server** (siehe [Netstock-Dokumentation](/doku/netstock#voraussetzungen)) oder in einer
Jobby-Aktion wie **Download von FTP-Server** (siehe [Jobby-Dokumentation](/doku/jobby)).

## Änderungsverlauf und Download

Über die Links **Änderungsverlauf** und **Download** am unteren Rand der Seitenleiste öffnen Sie in
Ihrem Browser die Übersicht der ausgelieferten Versionen bzw. den Download der aktuellen
arpaTools-Version.