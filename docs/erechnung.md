# Dokumentation arpaTools E-Rechnung

## Rechnung aus der Wawi prüfen lassen

Sie können eine Rechnung in der JTL-Wawi von Hand prüfen lassen, bevor sie zum Kunden geht. Dafür klicken Sie an der
Rechnung einen Workflow an. Kurz darauf bekommen Sie eine Mail mit dem Ergebnis. Dabei wird nichts an den Kunden
geschickt, nichts angehalten und nichts in der Wawi geändert.

### Was Sie in der Mail bekommen

Die Mail geht an Ihre Adresse als Wawi-Benutzer. Der Betreff nennt die Rechnungsnummer und das Ergebnis:

- **gültig**: Die Rechnung ist in Ordnung.
- **gültig mit Hinweisen**: Die Rechnung ist verwendbar, die Prüfung hat aber Hinweise.
- **gültig nach Reparatur**: Die XML der Rechnung ist gültig, in der PDF war nur die Angabe `fx:Version` leer oder falsch (sie sagt,
  welche ZUGFeRD-Version die PDF enthält). Beim Versand über ArpaTools wird das repariert. Die Prüfung selbst ändert
  nichts, angehängt ist das Original.
- **ungültig**: Die Rechnung besteht die Prüfung nicht. Die Gründe stehen in der Mail.

An der Mail hängen der Prüfbericht als HTML-Datei und die geprüfte Rechnung; eine Rechnung, die zu groß zum Prüfen war,
hängt nicht an. Ein Beispiel für den Betreff:
`E-Rechnung RE202611167: gültig`.

Die geprüfte Datei wird danach aus dem Prüfordner gelöscht. Sie bekommen den Bericht also genau einmal. Ließ er sich nicht verschicken, wird die
Datei trotzdem gelöscht, und der Job steht als fehlgeschlagen.

### Einmalig einrichten (Einrichtungsservice)

Die Einrichtung in der Wawi übernimmt in der Regel der Einrichtungsservice der go eCommerce GmbH. Sie läuft in drei Schritten.

1. **Beispieljobs anlegen.** In ArpaTools unter E-Rechnung, Reiter „Prüfen“, den Knopf „Beispieljob anlegen“ wählen. Im
   Dialog legen zwei Häkchen fest, welche Jobs entstehen: **Versandjob anlegen** („E-Rechnung prüfen und versenden“) ist
   vorbelegt, **Prüfjob anlegen** („Interne Prüfung“) ist zunächst aus. Für die interne Prüfung setzen Sie das Häkchen beim
   Prüfjob. Ohne gewählten Job lässt sich der Knopf nicht drücken. Wählen Sie nur den Prüfjob, brauchen Sie weder Eingangs-, Ablage- und
   Fehlerordner noch die Fehlermail-Adresse, diese Felder sind dann ausgegraut. „Standardordner anlegen“ trägt dann den Ordner `in` als Prüfordner ein; das Mailkonto bleibt Pflicht. Das Feld
   **Prüfordner** ist nur aktiv, wenn der Prüfjob gewählt ist. Mit Versandjob ist es mit dem Eingangsordner `in` vorbelegt. Dann nutzen
   beide Jobs denselben Ordner und dieselbe Speichern-Vorlage in JTL. Wer einen eigenen Ordner für die Prüfung möchte, trägt
   ihn dort ein; er darf nicht der Ablage- oder Fehlerordner sein. Die Jobs sind Beispiele: Prüfen Sie die Einstellungen,
   passen Sie sie an und führen Sie den Ablauf einmal zur Probe aus.
   **Zugriff auf die Ordner:** „Standardordner anlegen“ schützt einen neu angelegten Grundordner, und der Beispieljob schützt
   einen neu angelegten Prüfordner genauso. Diese Ordner sind dann nur für Administratoren, das Systemkonto (SYSTEM) und das
   Windows-Konto freigegeben, unter dem Sie die Jobs einrichten; andere angemeldete Benutzer sehen die Rechnungen nicht. Der
   Workflow läuft zeitverzögert über die Worker-Wawi, die PDF wird also unter deren Konto gespeichert und geprüft, nicht unter
   dem Konto des Sachbearbeiters, der den Workflow auslöst. Speichert die Worker-Wawi oder startet sie ArpaTools unter einem
   anderen Konto, geben Sie diesem Konto die Ordner frei, den Prüfordner eingeschlossen (Rechtsklick auf den Ordner,
   Eigenschaften, Sicherheit). Einen Grundordner, den es schon gibt, ändert ArpaTools nicht; es legt nur die fehlenden
   Unterordner an. Ist ein vorhandener Ordner für alle angemeldeten Benutzer beschreibbar, nur eine Verknüpfung auf einen anderen Ort oder gehört er einem fremden Benutzer,
   warnt ArpaTools Sie davor; die Rechte lässt es unverändert, Sie schränken sie dann selbst ein oder wählen einen anderen Ordner.
   Kann ArpaTools die Rechte nicht setzen, bleibt der Ordner trotzdem bestehen und Sie erhalten eine Warnung.

   ![Dialog „Beispieljob anlegen“ mit den Häkchen für Versandjob und Prüfjob, dem Grundordner mit dem Knopf „Standardordner anlegen“ und den Feldern für Eingangs-, Ablage-, Fehler- und Prüfordner](bilder/erechnung-beispieljob-dialog.png)

2. **Rückfalladresse eintragen.** In ArpaTools unter E-Rechnung, Einstellungen, Abschnitt „Prüfung“, das Feld „Rückfalladresse
   für Prüfberichte“ füllen (mehrere Adressen mit `;` getrennt). Diese Adresse bekommt den Bericht, wenn die Adresse des
   Wawi-Benutzers fehlt oder ungültig ist. War sie ungültig, trägt der Bericht den Hinweis „Adresse aus dem Workflow ungültig“. Bleibt das
   Feld leer und fehlt die Adresse des Benutzers, wird kein Bericht verschickt.

   ![Einstellungen E-Rechnung, Abschnitt Prüfung, mit den Schaltern für die Prüfung, den Grenzen und ganz unten dem Feld „Rückfalladresse für Prüfberichte“](bilder/erechnung-einstellungen-pruefung.png)

3. **Workflow in JTL anlegen.** In ArpaTools unter E-Rechnung, Einstellungen, Abschnitt „Workflow-Aufruf“, den Job „Interne
   Prüfung“ wählen. Dort stehen „Programm/Skript“, „Parameter“ und das Template für die Speichern-Vorlage mit je einem
   Kopieren-Knopf. Der Parameter enthält die Adresse des angemeldeten Wawi-Benutzers (`mailan`). Der Prüfjob lädt nur die
   Datei des Aufrufs (`{param:datei}` im Filter von „Datei laden“); ändern Sie das nicht in einen Filter wie `*.pdf`, sonst
   könnte eine fremde Rechnung an diese Adresse gehen. In JTL legen Sie einen
   **manuellen Workflow** an der Rechnung an, mit der Aktion „Ausführen“ und diesen Werten, und stellen die
   Speichern-Vorlage mit dem Template aus dem Abschnitt ein. „Aktion bei vorhandener Datei“ steht auf „Ersetze bestehende
   Datei“. Stellen Sie außerdem über „Ausführungsplan (Zeitverzögert)“ die Option „In `<Stunden:Minuten>`“ auf 0 Stunden und
   1 Minute. Dann führt die Worker-Wawi den Workflow auf dem Server aus, wo ArpaTools und der Ordner liegen. Ohne diese
   Einstellung läuft ein Workflow an Ihrem Arbeitsplatz, und dort erreicht er weder den Ordner noch ArpaTools. Dafür muss eine
   Worker-Wawi aktiviert sein. Das gilt für den Prüfjob und genauso für den Workflow des Versandjobs. Die Hinweise im Abschnitt „Workflow-Aufruf“ nennen die weiteren Einstellungen. Wählen Sie dort den Prüfjob, zeigt der Abschnitt eine eigene Anleitung für den manuellen Workflow.

   ![Abschnitt Workflow-Aufruf mit dem Job „Interne Prüfung“: Dateinamenmuster, Programm/Skript und Parameter mit der Adresse des angemeldeten Wawi-Benutzers, darunter „Auf Datei warten“](bilder/erechnung-workflow-pruefjob.png)

Der Prüfordner ist derselbe Ordner, in den die Speichern-Vorlage schreibt. Ist er gleich dem Eingangsordner `in`, reicht die
Vorlage, die schon für den Versand eingerichtet ist.

### Im Alltag

1. Rechnung in der Wawi öffnen oder in der Liste markieren.
2. Den manuellen Workflow „Interne Prüfung“ ausführen.
3. Etwa eine Minute warten. Der Workflow ist zeitverzögert eingestellt und läuft über die Worker-Wawi auf dem Server, nicht
   an Ihrem Arbeitsplatz. Danach kommt die Mail mit dem Ergebnis an Ihre Adresse.

Wenn die Mail ausbleibt, schauen Sie im Jobby-Protokoll nach. Findet der Job die Datei nicht, oder schreibt die Wawi sie noch, wenn die Wartezeit abläuft, bekommen Sie eine Mail mit dem
Betreff „E-Rechnung: keine Datei zum Prüfen gefunden“, die den Dateinamen und den Namen des Ordners nennt (nicht den ganzen Pfad). Meist stimmt dann der Ordner
der Speichern-Vorlage nicht mit dem Prüfordner überein. Der Job steht in der Jobliste in diesem Fall als fehlgeschlagen, obwohl
die Mail rausging. Das ist gewollt. Er steht auch dann als fehlgeschlagen, wenn der Prüfbericht nicht verschickt werden konnte,
zum Beispiel weil das Mailkonto nicht funktioniert. Ein Prüfergebnis „ungültig“ lässt den Job nicht fehlschlagen.

Kommt statt des Berichts eine Mail mit dem Betreff „E-Rechnung: Prüfung abgebrochen“, hat der Lauf samt Unterjobs mehr als
eine Datei geladen. Mit Ihrer Adresse aus dem Workflow darf der Lauf genau eine Datei laden, sonst geht nichts an Sie; die
Mail nennt die Anzahl, aber keine Datei und keine Rechnung. Stellen Sie den Filter von „Datei laden“ im Prüfjob wieder auf
`{param:datei}` und prüfen Sie, ob der Job weitere Jobs mit Dateien startet. Die Dateien bleiben im Ordner liegen, der Job
steht als fehlgeschlagen.

### Gut zu wissen

- Der Prüfbericht samt Original-PDF geht an die Adresse, die der Workflow als `mailan` mitgibt, also an die Mail des Wawi-Benutzers,
  der den Workflow auslöst, oder an die Adresse, die im Workflow steht. Diese Adresse sollte intern sein. Eine Sperre auf die
  eigene Domain gibt es nicht.
- Mit dieser Adresse darf der Lauf genau eine Datei laden, sonst geht nichts an sie. Lädt der Job mehr als eine Datei (etwa
  mit dem Filter `*.pdf`), bekommt sie keinen Bericht und keine PDF, sondern einmal die Mail „E-Rechnung: Prüfung abgebrochen“
  ohne Anhang. Die Dateien werden dann nicht gelöscht, und der Job steht als fehlgeschlagen. Das gilt auch, wenn ein Unterjob
  die zweite Datei lädt. Berichte an die Rückfalladresse sind davon nicht betroffen, dorthin geht für jede Datei ein Bericht.
- Teilen sich Prüf- und Versandjob den Ordner `in`, löscht eine interne Prüfung auch eine Rechnung, die dort noch liegt. Der
  Beispiel-Versandjob verschiebt nicht verschickte Rechnungen in seinen Fehlerordner; nur ein Versandjob ohne Fehlerordner
  lässt sie nach einem gescheiterten Mailversand für einen neuen Versuch im Ordner `in` liegen. In der Praxis überschreibt die Speichern-Vorlage
  („Ersetze bestehende Datei“) die Datei vorher. Wer das ausschließen will, wählt einen eigenen Prüfordner.

- Nutzt die Prüfung den Eingangsordner `in` des Versandjobs, kann ein Versandjob, der alle PDFs des Ordners auf einmal
  verarbeitet (Filter wie `*.pdf`), die Prüfdatei mit versenden, wenn beide gleichzeitig laufen. Der Beispieljob für den
  Versand lädt nur die eine Datei des Aufrufs und ist davon nicht betroffen. Haben Sie so einen Sammeljob, tragen Sie für die
  Prüfung einen eigenen Ordner ein.
- Die Prüfung läuft mit den Einstellungen der Aktion „E-Rechnung prüfen“ (zum Beispiel Reparatur an oder aus). Ist die
  Reparatur ausgeschaltet, steht bei einer reparierbaren Rechnung ein Hinweis im Bericht.
- Der Bericht wird nur im Job „Interne Prüfung“ so erzeugt. In einem Versandjob gilt weiter: ungültige Rechnungen werden
  angehalten und die Fehlermail geht an die eingetragene Fehlermail-Adresse.

## Workflow für den Versand: Warten und Testen

Diese Einstellungen finden Sie unter E-Rechnung, Einstellungen, Abschnitt „Workflow-Aufruf“. Wählen Sie dort den Versandjob.
Der Abschnitt erzeugt den Text für das Feld „Parameter“ der JTL-Workflow-Aktion „Ausführen“. Ihre Einstellungen werden dabei
nicht gespeichert: Beim nächsten Öffnen steht alles wieder auf der Vorgabe, und Sie kopieren den Text jeweils frisch in JTL.
Bereits angelegte JTL-Workflows laufen unverändert weiter. Wollen Sie das Warten oder den Testmodus nutzen, kopieren Sie den
neuen Parametertext in den Workflow.

Die Namen `warten` und `test` sind für diese beiden Einstellungen reserviert. Verwenden Sie sie nicht für eigene Angaben im
Workflow-Aufruf, etwa als Platzhalter `{param:test}` in einer Mailvorlage. Nutzt ein Job einen der beiden Namen schon als eigenen
Platzhalter in „Datei laden“, behält er dort seine Bedeutung; dann wird weder gewartet noch getestet, und im Jobby-Protokoll
steht eine Warnung.

![Abschnitt Workflow-Aufruf mit dem Versandjob: Parameter mit warten, test und mailan, darunter die Haken „Auf Datei warten“ mit 10 Sekunden und „Testmodus“ mit dem Feld „Testadresse“](bilder/erechnung-workflow-versand.png)

### Ein Workflow genügt: „Auf Datei warten“

JTL schreibt die PDF einer Rechnung oft erst einige Sekunden nach dem Start des Workflows. Findet ArpaTools die Datei in diesem
Moment noch nicht, bricht der Job mit „keine Datei gefunden“ ab. Mit dem Haken **Auf Datei warten** sucht der Job stattdessen
jede Sekunde noch einmal, bis die PDF da ist und JTL sie fertig geschrieben hat.

- Der Haken ist vorbelegt, die Wartezeit steht auf **10 Sekunden**. Sie können 1 bis 60 Sekunden einstellen.
- Ist die Datei nach Ablauf der Zeit nicht da, verhält sich der Job wie bisher: Fehlermail und Job als fehlgeschlagen. Ist sie
  da, aber noch in Arbeit, steht im Protokoll „still in use“.
- Der Job meldet im Jobby-Protokoll, dass er wartet und nach wie vielen Sekunden er die Datei gefunden hat.
- Das Warten gilt nur, wenn der Job im Filter von „Datei laden“ den Dateinamen aus dem Aufruf verwendet (`{param:datei}`),
  wie es der Beispieljob tut. Die Interne Prüfung nutzt dieselbe Einstellung.

Damit brauchen Sie keinen zweiten, späteren Workflow als Nachholversuch. Ein Workflow, der beim Festschreiben der Rechnung
startet, reicht.

### Den Versand testen: „Testmodus“

Mit dem Haken **Testmodus** lässt sich der Versand ausprobieren, ohne dass eine Mail an einen Kunden geht. Alles andere läuft
wie im Echtbetrieb: ArpaTools prüft die Rechnung und ermittelt die Empfängeradresse des Kunden mit allen Quellen (eigenes Feld
am Kunden, Rechnungsadresse, Angabe in der Rechnung, Stammdaten, Weiterleitung). Die Mail geht aber an eine Testadresse.

1. Legen Sie in JTL einen **eigenen Workflow nur für den Test** an, den Sie von Hand an einer Rechnung auslösen. Nutzen Sie
   dafür nicht den Workflow, der im Alltag läuft.
2. Setzen Sie im Abschnitt „Workflow-Aufruf“ den Haken **Testmodus** und tragen Sie optional eine **Testadresse** ein. Mehrere
   Adressen trennen Sie mit Semikolon oder Komma. Ist die Adresse keine gültige Mailadresse, zeigt der Abschnitt eine Warnung
   statt des Parametertexts.
3. Kopieren Sie den Parametertext in den Test-Workflow und lösen Sie ihn an einer Rechnung aus.

**Wer die Testmail bekommt:** die Testadresse, wenn Sie eine eingetragen haben, sonst die Rückfalladresse aus den Einstellungen
(Abschnitt „Versand“, Feld „Rückfalladresse, wenn die Rechnung keine Käuferadresse hat“; hat die Aktion „E-Rechnung Mailversand“
eine eigene Rückfalladresse, gilt diese). Die „Rückfalladresse für Prüfberichte“ im Abschnitt „Prüfung“ zählt hier nicht. Ist beides leer, geht keine Mail raus, Sie bekommen eine Fehlermail, und der Job steht als
fehlgeschlagen.

**Woran Sie die Testmail erkennen:** Der Betreff beginnt mit `[TEST, wäre an <Adresse des Kunden>]`. So sehen Sie, an wen die
Mail im Echtbetrieb gegangen wäre. Landete die Rechnung bei der Weiterleitung, steht stattdessen `[TEST, Weiterleitung: <Grund>]`
mit dem Grund im Betreff (ohne bekannten Grund nur `[TEST, Weiterleitung]`). Der Betreff ist auf 255 Zeichen begrenzt, ein sehr langer Betreff wird am Ende gekürzt. Im
Testmodus geht keine Blindkopie raus.

**Was der Testmodus nicht tut:**

- Er trägt kein Maildatum in der Wawi ein. Die Rechnung gilt dort weiter als **nicht versendet**.
- Er legt keinen Eintrag an, der einen zweiten Versand verhindern würde. Löst derselbe Workflow dieselbe Rechnung noch einmal
  aus, geht wieder eine Testmail raus.
- Die Regel „eine Datei je Lauf“ gilt im Test weiter, sobald eine Adresse angegeben ist (auch die Testadresse): Lädt der Lauf mehr als eine Datei, geht nichts an diese Adresse. Nur ohne angegebene Adresse, wenn die Testmail an die hinterlegte Rückfalladresse geht, darf der Lauf mehrere Dateien verschicken.

**Wichtig: Die Rechnung ist nach dem Test noch nicht beim Kunden.** Der Job läuft nach der Testmail normal weiter, die Datei
landet zum Beispiel im Ablageordner `out`. Versenden Sie die Rechnung danach **echt**, indem Sie den normalen Workflow für sie
auslösen. Die Datei im Ablageordner wird dabei ersetzt. Der Testmodus ist deshalb für Testrechnungen oder einen abgestimmten
Testzeitpunkt gedacht, nicht für den laufenden Betrieb. Im normalen Workflow lassen Sie den Haken aus.

## Maildatum in der Wawi

Verschickt ArpaTools eine Rechnung per Mail an den Kunden, kann es das in der Wawi vermerken, so wie die Wawi es nach einem
eigenen Versand tut. Die Rechnung bekommt dann in ihrer Ausgabehistorie den Eintrag „per Mail ausgegeben“, und das
Maildatum ist gesetzt. Als Absender des Eintrags steht der Wawi-Benutzer, den Sie dafür einstellen.

### Einstellen

In ArpaTools unter E-Rechnung, Einstellungen, Abschnitt „Versand“, ganz unten:

- **Versanddatum in der Wawi eintragen**: der Schalter. Er ist zunächst **aus**.
- **Wawi-Benutzer für den Versandeintrag**: unter diesem Benutzer steht der Eintrag in der Wawi. Die Auswahl ist nur bei
  eingeschaltetem Schalter aktiv. Wird der Benutzer später in der Wawi gelöscht, trägt ArpaTools nichts mehr ein und
  vermerkt das im Jobby-Protokoll. Die Mail an den Kunden geht trotzdem raus.

![Einstellungen E-Rechnung, Abschnitt Versand, mit Mailkonto, Fehlermail, Rückfalladresse, Blindkopie, Sperrfrist, Mailvorlage und ganz unten dem Schalter „Versanddatum in der Wawi eintragen“ und dem Wawi-Benutzer für den Versandeintrag](bilder/erechnung-einstellungen-maildatum.png)

### Wenn der Schalter aus ist

Ist der Schalter aus, setzt ArpaTools kein Maildatum. In der Wawi sieht die Rechnung dann aus, als wäre sie nicht
versendet. Wer in der Wawi danach noch über „Mailen“ versendet, schickt die Rechnung ein zweites Mal und dabei ungeprüft,
also womöglich eine ungültige E-Rechnung. Klären Sie deshalb, wer in Ihrem Haus Rechnungen verschickt, bevor Sie den
Schalter aus lassen.

### Wann ArpaTools das Maildatum setzt

Der Schalter allein reicht nicht. ArpaTools setzt das Maildatum nur, wenn alles davon zutrifft:

- Die Rechnung wurde von der Aktion „E-Rechnung Mailversand“ verschickt, also vom Versandjob. Der Job „Interne Prüfung“
  setzt nie ein Maildatum, er schickt nur den Prüfbericht.
- Die Mail ist wirklich rausgegangen. Bei einem Probelauf, bei einem Fehler beim Senden oder wenn die Mail wegen der
  Sperrfrist nicht noch einmal geschickt wurde, gibt es keinen Eintrag.
- Die Adresse stammt aus der Wawi: aus dem eigenen Feld am Kunden, aus der Rechnungsadresse oder aus den
  Kundenstammdaten. Die Käuferadresse aus der Rechnung selbst (BT-49) nimmt ArpaTools nur, wenn die Rechnung in der Wawi
  nicht gefunden wurde, keine Rechnungsnummer hat oder keine Handelsrechnung ist. In all diesen Fällen gibt es kein
  Maildatum.
- Die Mail ging **nicht** an die Rückfalladresse. Eine Weiterleitung ist kein Versand an den Kunden.
- Die Adresse kam **nicht** aus dem Parameter `mailan`. Diese Adresse gibt der Workflow von außen vor, oft ist es eine
  interne Adresse oder ein Test. Mit `mailan` darf der Lauf genau eine Datei laden, sonst geht nichts raus: Lädt
  „Datei laden“ samt Unterjobs mehr als eine Datei, geht keine Rechnung an `mailan`, auch dann nicht, wenn die Prüfung
  alle bis auf eine anhält. Die Rechnungen kommen dann mit der Fehlermail an die Fehlermail-Adresse und bleiben im Ordner, oder sie landen im
  Fehlerordner, wenn der Job einen hat (wie der Beispiel-Versandjob).
  Mitgezählt wird jedes „Datei laden“ des Laufs, auch eines, das zum Beispiel nur ein Logo oder eine CSV lädt. Übergibt der
  Job seine eine Datei mit „Job starten“ an einen weiteren Job, zählt sie dort nicht ein zweites Mal.
  Ein Job mit `mailan` lädt deshalb im Filter von „Datei laden“ immer nur die Datei des Aufrufs (`{param:datei}`). Bei
  einem Filter wie `*.pdf` mit nur einer Datei im Ordner könnte diese eine Datei trotzdem die Rechnung eines anderen
  Kunden sein.
- Es ist eine Handelsrechnung (Rechnungsart 380 im Feld BT-3). Gutschriften und Korrekturrechnungen kennt die Wawi so
  nicht, für sie gibt es keinen Eintrag.
- Die Rechnung ist in der Wawi eindeutig zu finden: genau eine Rechnung mit dieser Nummer, und der Käufer auf der Rechnung
  passt zur Rechnungsadresse in der Wawi.

Ist der Schalter an und die Mail beim Kunden, aber eine der Bedingungen fehlt, steht im Jobby-Protokoll, warum kein
Maildatum gesetzt wurde. Klappt der Eintrag in der Wawi nicht,
etwa weil die Rechnung gerade gesperrt ist, bleibt die Mail trotzdem verschickt; das Protokoll enthält dann eine Warnung.