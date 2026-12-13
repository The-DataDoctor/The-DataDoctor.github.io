---
title: "Vor der Operation am offenen Herzen: Index Empfehlungen virtuell testen"
date: 2026-12-13
draft: true
translationKey: "index-advise"
slug: "vor-der-operation-am-offenen-herzen-index-empfehlungen-virtuell-testen"
tags: ["Db2", "Performance", "Indexe", "Automation"]
categories: ["Rezepte"]
summary: "db2advis sagt dir nur, wie viel alle empfohlenen Indexe zusammen bringen. Ein Shell Skript, das jeden Index einzeln bewertet, nach Timerons, I/O und CPU."
---
`db2advis` empfiehlt dir fünf Indexe und verspricht, dass dein Workload 80 Prozent billiger wird. Legst du alle fünf an?

Indexe in einer Produktionsdatenbank anzulegen ist eine Operation am offenen Herzen: Es kostet Platz, bremst Schreibzugriffe, und der Aufbau auf einer großen Tabelle dauert. In diesem Post geht es um ein kleines Shell Skript, mit dem du die Operation vorher proben kannst. Es bewertet jeden empfohlenen Index einzeln, bei Bedarf auch in Kombination, und zeigt, was mit I/O und CPU passiert. English version: [English version](/en/posts/before-production-surgery-dry-running-index-recommendations/).

## Idee und Problemstellung

Indexanalyse klingt einfach: teure Statements finden, den Advisor fragen, anlegen, was er empfiehlt, fertig. In der Praxis gibt es zwei Fallen.

**Ein Index ist nicht umsonst, und er wirkt nicht nur auf I/O.** Der offensichtliche Effekt eines guten Index ist weniger I/O, weil Db2 weniger Pages lesen muss. Ein Index ändert aber den Plan, und ein anderer Plan kann auch die CPU Kosten eines Statements verändern, in beide Richtungen. Ein Index, der I/O spart, kann ein Statement auf der CPU Seite trotzdem teurer machen. Wenn dein System CPU gebunden ist, ist das wichtig. Dazu kommt: Jeder Index kostet Plattenplatz und bremst Inserts, Updates, Deletes und Loads.

**`db2advis` nennt dir nur die Summe.** Der Advisor empfiehlt eine Menge von Indexen und meldet die Verbesserung für die ganze Menge. Er sagt nicht, welcher der fünf Indexe für den Gewinn verantwortlich ist. Oft liefern ein oder zwei Indexe fast alles, und der Rest bringt kaum etwas oder schadet sogar. Du zahlst für alle fünf, mit Plattenplatz und Wartungsaufwand, und siehst nicht, auf welche du hättest verzichten können.

Was ich stattdessen wollte: eine Tabelle, die sagt "Index A allein spart so viel, Index B allein spart so viel, A und B zusammen sparen so viel", aufgeteilt in I/O und CPU, ohne einen einzigen echten Index anzulegen.

> [!note] Hintergrund: db2advis, Explain Modes und Timerons (diesen Kasten kannst du überspringen, wenn du sie kennst)
>
> **`db2advis`** ist der Db2 Index Advisor. Er nimmt SQL Statements, lässt den Optimizer nach Indexen suchen, die sie billiger machen würden, und schreibt die Empfehlungen aus. Dieselbe Funktion gibt es über den Explain Mode `RECOMMEND INDEXES`, der die Informationen in die Explain Tabellen schreibt, und genau diesen nutzt das Skript.
>
> **Explain Modes** sind ein Special Register. Mit `SET CURRENT EXPLAIN MODE <mode>` kompiliert der Optimizer explainable Statements (`SELECT`, `VALUES`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`), führt sie aber nicht aus (Vorsicht, das gilt nicht für jede Statement Art, siehe den Warnhinweis im nächsten Abschnitt), und schreibt sein Ergebnis in die Explain Tabellen. Drei Modes sind hier wichtig:
> - `EXPLAIN`: Plan mit den echten, vorhandenen Indexen kompilieren und speichern.
> - `RECOMMEND INDEXES`: zusätzlich den Optimizer Indexe empfehlen lassen, die helfen können, und sie in der Tabelle `ADVISE_INDEX` ablegen.
> - `EVALUATE INDEXES`: noch einmal kompilieren, aber so tun, als gäbe es die in `ADVISE_INDEX` markierten Indexe. Diese virtuellen Indexe arbeiten mit Statistiken, die Db2 schätzt, es wird nichts angelegt.
>
> **Timerons** sind die Einheit, in der der Optimizer die Kosten eines Plans misst. Ein Timeron mischt CPU, I/O und ein bisschen Netzwerk in eine Zahl. Es ist keine Zeit und lässt sich nicht in Sekunden umrechnen. Ich nenne sie gern "IBM Credits": das Spielgeld des Optimizers, brauchbar zum Vergleich zweier Pläne desselben Statements, nutzlos als Messwert für die echte Laufzeit.

## Herangehensweise

Die Idee ist nicht neu. Teile meiner Implementierung beruhen auf einem Vortrag von **Marcel Scheibe**, "From Index Surprise to Index Advise", den er 2020 bei einer deutschen Db2 User Group gehalten hat. Er zeigt darin, wie man nicht der Summe vertraut, sondern die Empfehlungen des Advisors systematisch mit virtuellen Indexen bewertet. Das Skript ist meine Umsetzung dieser Idee und geht über das hinaus, was im Vortrag beschrieben wird.

Der Ablauf:

1. **Workload einlesen.** Das Skript nimmt eine Datei mit SQL Statements. Jedes Statement kann ein Gewicht haben, also wie oft es theoretisch ausgeführt wird. Explainable Statements (`SELECT`, `VALUES`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`) werden nur kompiliert, nicht ausgeführt. Für andere Statement Arten siehe den Warnhinweis unter der Liste!
2. **Baseline.** Alle Statements mit `EXPLAIN` kompilieren und die Kosten jedes Statements merken. Die Kosten stammen aus dem `RETURN` Operator jedes Plans. Diesen findet man in der Tabelle `EXPLAIN_OPERATOR` (`OPERATOR_TYPE = 'RETURN'`), in den Spalten `TOTAL_COST`, `IO_COST` und `CPU_COST`. Über die Tabelle `EXPLAIN_STATEMENT` kann man Statements mit ihrem Plan verknüpfen.
3. **Empfehlungen.** Alle Statements noch einmal mit `RECOMMEND INDEXES` kompilieren. Der Advisor schreibt seine Vorschläge in die Tabelle `ADVISE_INDEX`: Tabelle, Spalten (`COLNAMES`), Eindeutigkeit, geschätzte Größe (`NLEAF`).
4. **Alle Indexe zusammen.** In `ADVISE_INDEX` bei allen empfohlenen Zeilen `USE_INDEX = 'Y'` setzen und mit `EVALUATE INDEXES` kompilieren. Das ist die Zahl, die auch `db2advis` dir nennt.
5. **Jeder Index allein.** Für jeden empfohlenen Index nur diese eine Zeile auf `USE_INDEX = 'Y'` setzen, wieder mit `EVALUATE INDEXES` kompilieren und die Kosten ermitteln.
6. **Kombinationen, optional.** Für zwei, drei oder mehr Indexe gleichzeitig den Schritt davor für jede Kombination wiederholen. Wie weit das geht, bestimmst du per Parameter.
7. **Report.** Die Kosten jedes Durchlaufs mit der Baseline vergleichen: Total Cost, I/O Cost und CPU Cost, jeweils als Differenz und in Prozent, gewichtet und ungewichtet. Das Ergebnis ist eine SQL Datei. Alle Auswertungen sind als SQL Kommentar enthalten und nur die `CREATE INDEX` Statements als unkommentierte Zeilen.

Am Ende setzt das Skript die `USE_INDEX` Flags wieder auf `N`, damit keine aktiven Advise Zeilen zurückbleiben.

> [!danger] Warnung: Der Explain Mode schützt dich nicht vor DDL
> Du könntest annehmen, dass in einem Explain Mode nichts ausgeführt wird. Das stimmt **bei den meisten Statements, die die Datenbank verändern, nicht**. Ich habe das unter Db2 11.5.9 mit `SET CURRENT EXPLAIN MODE EXPLAIN` getestet:
>
> | Statement | Meldung von Db2 | Wirklich ausgeführt? |
> |---|---|---|
> | `CREATE TABLE` | `DB20000I` (erfolgreich) | ja, die Tabelle wurde angelegt |
> | `ALTER TABLE ... ADD COLUMN` | `DB20000I` | ja, 2 Spalten hinzugefügt |
> | `DROP TABLE` | `DB20000I` | ja, die Tabelle war weg |
> | `CREATE INDEX` | `DB20000I` | ja, der Index wurde angelegt |
> | `CREATE VIEW` | `DB20000I` | ja, die View wurde angelegt |
> | `COMMENT ON TABLE` | `DB20000I` | ja, der Kommentar wurde gesetzt |
> | `GRANT SELECT ... TO PUBLIC` | `DB20000I` | ja, die Privilegien wurden vergeben |
> | `TRUNCATE TABLE ... IMMEDIATE` | `DB20000I` | ja, die Tabelle wurde geleert |
> | `INSERT` / `UPDATE` / `DELETE` | `SQL0217W` | nein, Daten unverändert |
>
> Nur explainable Statements werden kompiliert, ohne ausgeführt zu werden (die Warnung `SQL0217W` zeigt es dir): `SELECT`, `VALUES`, `INSERT`, `UPDATE`, `DELETE` und `MERGE`. DDL und ähnliche Statements (zum Beispiel auch `REVOKE`) laufen wirklich und werden sofort committet. Db2 meldet Erfolg, als wäre nichts Besonderes passiert.
>
> **Das Skript prüft das nicht.** Es merkt erst nach dem ersten Durchlauf, dass etwas nicht stimmt, wenn die Anzahl der Pläne nicht zur Anzahl der Statements passt. Dann ist das schädliche Statement schon ausgeführt. **Nimm nur explainable Statements in die Workload Datei auf** und prüfe die Datei vor jedem Lauf.

## Umsetzung

Das Skript habe ich mit Hilfe von **Claude Code** gebaut. Ich kenne den Ablauf und habe Teile des Skripts selbst geschrieben. Alles, was Claude geschrieben hat, habe ich gegengeprüft. Die Verantwortung für das Skript trage ich, nicht Claude.

Das Komplexeste, was Claude umgesetzt hat, ist nicht die Funktionalität des Skripts. Der Ablauf oben ist eine Schleife um ein paar `SET` und `UPDATE` Statements. Das Komplexeste von Claude ist die **Common Table Expression für den Report am Ende**: Sie holt die Kosten jedes Durchlaufs aus den Explain Tabellen, dreht sie in die drei Metriken, rechnet Differenzen und Prozente, gewichtet mit den Statement Häufigkeiten, sortiert die Indexe nach Ersparnis, baut aus `COLNAMES` das `CREATE INDEX` und gibt alles als ausgerichtete Zeilen aus. Die Report Logik liegt komplett in SQL, die Shell führt nur die Durchläufe aus und druckt das Ergebnis. Hier habe ich speziell das Formatieren der Ausgabe an Claude abgegeben.

Ein paar Dinge, die nicht offensichtlich waren:

- Der `db2` Befehl darf in einer Shell Funktion nicht in `$( ... )` laufen, weil die dadurch entstehende Subshell die Db2 Verbindung ihres erzeugenden Prozesses nicht erbt. Die Ausgabe läuft deshalb über temporäre Dateien.
- Jeder Explain Durchlauf wird über ein Zeitfenster identifiziert. Das Skript prüft, dass jedes Statement im Fenster genau einen Plan hat, und bricht ab, wenn die Anzahl nicht stimmt.
- Das Passwort für `-u` wird vom Terminal gelesen und über eine Datei mit eingeschränkten Rechten an Db2 übergeben, nicht über die Kommandozeile. Diese Datei wird direkt nach dem Verbinden zur Datenbank wieder gelöscht!

Das Skript und eine kurze README liegen hier: {{REPO_URL}}

## Ergebnis und Fazit

Hier ein echter Lauf gegen die `SAMPLE` Datenbank (angelegt mit `db2sampl`) unter Db2 11.5.9. Die Eingabedatei enthält vier Statements. Eine `--#SET FREQUENCY` Zeile legt das Gewicht der folgenden Statements fest, hier 1000, 50 und 1 Ausführungen (siehe den Hinweis darunter). Das sind `SELECT` Statements, sie werden also nur kompiliert und nicht ausgeführt:

```sql
--#SET FREQUENCY 1000
SELECT empno, firstnme, lastname
FROM employee
WHERE lastname = 'HAAS';

SELECT empno, salary
FROM employee
WHERE workdept = 'D11' AND job = 'DESIGNER';

--#SET FREQUENCY 50
SELECT e.lastname, d.deptname
FROM employee e
JOIN department d ON d.deptno = e.workdept
WHERE e.hiredate > '2005-01-01'
ORDER BY e.lastname;

--#SET FREQUENCY 1
SELECT sales_person, SUM(sales)
FROM sales
WHERE region = 'Ontario-North'
GROUP BY sales_person;
```

> [!warning] Stolperstein: `--#SET FREQUENCY` gilt nicht pro Statement
> Eine `--#SET FREQUENCY` Zeile gilt für **alle folgenden Statements**, bis die nächste `FREQUENCY` Zeile kommt. Im Workload oben hat das zweite Statement keine eigene `FREQUENCY` Zeile, es wird also ebenfalls mit 1000 gewichtet. Die Gewichte sind damit 1000, 1000, 50 und 1. Soll ein Statement einmal laufen, brauchst du davor eine `--#SET FREQUENCY 1` Zeile, falls du vorher bereits eine andere Frequency gesetzt hast. Ohne jede `FREQUENCY` Zeile gilt das Gewicht 1.

Dieser Aufruf zeigt beispielhaft eine Begrenzung auf die Kombination mit bis zu 5 Indexen. Empfohlen wurden nur 4, deshalb reduziert das Skript den Wert auf 4. Ab 3 Indexen je Kombination warnt es vor der Anzahl der zusätzlichen Durchläufe und will eine Bestätigung:

```
$ ./index_advise.sh -d sample -i ../../sql/index_advise_sample_workload.sql -c 5
-- index_advise.sh  database=sample  input=../../sql/index_advise_sample_workload.sql  2026-12-10 14:17:10
-- explain schema: SYSTOOLS   statements: 4
-- NOTE: -c 5 reduced to 4 (number of recommended indexes)
-- WARNING: -c 4 with 4 indexes: 11 combinations = 11 additional passes over 4 statements. This can take a long time.
-- Type yes to continue: yes
-- (confirmed interactively)
```

Die Bestätigung wird interaktiv abgefragt. Für die Nutzung in Skripten habe ich aber einen bewusst langen Bestätigungsparameter `-yesToCombinationWarning` hinzugefügt.

Die Ausgabe hat drei Teile. Zuerst die Gesamtverbesserung mit allen empfohlenen Indexen. Diese entspricht bis auf die Unterscheidung zwischen gewichtet und ungewichtet der Ausgabe von db2advis. Dann jeder einzelne Index, sortiert nach der größten gewichteten Timeron Ersparnis, gefolgt von seinem `CREATE INDEX`. Der Kommentar zum `CREATE INDEX` enthält auch eine geschätzte Größe des Index. Diese weicht überraschenderweise teilweise von den db2advis Angaben ab. Dann die Kombinationen aus zwei, drei und vier Indexen im selben Format. Die Ausgabe unten ist gekürzt: Alle vier Einzelindexe sind drin, von den Kombinationen nur die beste je Größe. Gekürzte Stellen sind mit `[...]` markiert.

```
-- TOTAL IMPROVEMENT (all 4 recommended indexes, negative = cheaper)
--         --------------------------- weighted ---------------------------   -------------------------- unweighted --------------------------
-- metric              before             after              diff    diff %               before             after              diff    diff %
-- timerons          14333.97          14315.73            -18.24   -0.13 %                34.12             34.08             -0.04   -0.12 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      126476931.20     -125250323.64  -49.76 %            635171.66         360822.64        -274349.02  -43.19 %
--
-- SINGLE INDEX IMPROVEMENT (only this index switched on, biggest weighted timeron saving first)
-- Note: the single improvements need not add up to the total (indexes influence each other).
--
-- INDEX IDX2612101417120 on DB2INST1.EMPLOYEE  est. size: 0.02 MB
-- timerons          14333.97          14321.45            -12.51   -0.09 %                34.12             34.10             -0.01   -0.04 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      165820266.56      -85906988.28  -34.13 %            635171.66         549264.67         -85906.99  -13.53 %
CREATE INDEX "DB2INST1"."IDX2612101417120" ON "DB2INST1"."EMPLOYEE" ("LASTNAME" ASC, "FIRSTNME" ASC, "EMPNO" ASC) ALLOW REVERSE SCANS COLLECT STATISTICS;
--
-- INDEX IDX2612101417270 on DB2INST1.EMPLOYEE  est. size: 0.02 MB
-- timerons          14333.97          14328.74             -5.23   -0.04 %                34.12             34.11             -0.01   -0.02 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      215837649.37      -35889605.47  -14.26 %            635171.66         599282.05         -35889.61   -5.65 %
CREATE INDEX "DB2INST1"."IDX2612101417270" ON "DB2INST1"."EMPLOYEE" ("JOB" ASC, "WORKDEPT" ASC, "SALARY" ASC, "EMPNO" ASC) ALLOW REVERSE SCANS COLLECT STATISTICS;
--
-- INDEX IDX2612101417540 on DB2INST1.EMPLOYEE  est. size: 0.02 MB
-- timerons          14333.97          14333.48             -0.49    0.00 %                34.12             34.11             -0.01   -0.03 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      248358706.41       -3368548.44   -1.34 %            635171.66         567800.69         -67370.97  -10.61 %
CREATE INDEX "DB2INST1"."IDX2612101417540" ON "DB2INST1"."EMPLOYEE" ("HIREDATE" ASC, "LASTNAME" ASC, "WORKDEPT" ASC) ALLOW REVERSE SCANS COLLECT STATISTICS;
--
-- INDEX IDX2612101418220 on DB2INST1.SALES  est. size: 0.02 MB
-- timerons          14333.97          14333.95             -0.01    0.00 %                34.12             34.11             -0.01   -0.04 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      251642073.39         -85181.45   -0.03 %            635171.66         549990.20         -85181.45  -13.41 %
CREATE INDEX "DB2INST1"."IDX2612101418220" ON "DB2INST1"."SALES" ("REGION" ASC, "SALES_PERSON" ASC, "SALES" ASC) ALLOW REVERSE SCANS COLLECT STATISTICS;
--
-- COMBINATIONS OF 2 INDEXES (only these indexes switched on, biggest weighted timeron saving first)
-- [...]
-- COMBINATION (2 indexes): IDX2612101417120 + IDX2612101417270
-- timerons          14333.97          14316.23            -17.74   -0.12 %                34.12             34.10             -0.02   -0.05 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      129930661.09     -121796593.75  -48.38 %            635171.66         513375.06        -121796.59  -19.18 %
-- [...]
-- COMBINATIONS OF 3 INDEXES (only these indexes switched on, biggest weighted timeron saving first)
-- [...]
-- COMBINATION (3 indexes): IDX2612101417120 + IDX2612101417270 + IDX2612101417540
-- timerons          14333.97          14315.74            -18.23   -0.13 %                34.12             34.09             -0.03   -0.08 %
-- io                 2101.00           2101.00              0.00    0.00 %                 5.00              5.00              0.00    0.00 %
-- cpu           251727254.84      126562112.66     -125165142.19  -49.72 %            635171.66         446004.09        -189167.56  -29.78 %
-- [...]
```

Die Spaltenköpfe und die drei Metrikzeilen wiederholen sich in jedem Block. Die wiederholten Köpfe habe ich hier weggelassen, in der vollständigen Ausgabe hat sie jeder Block.

### So liest du das

- **Timerons verstecken die Wahrheit.** Die Gesamtverbesserung liegt bei -0,13 Prozent Timerons, I/O ändert sich gar nicht, aber die gewichteten CPU Kosten sinken um 49,76 Prozent. Hättest du nur die Timerons angesehen, hättest du diese Indexe für nutzlos gehalten. Genau deshalb teilt das Skript die Kosten in die drei Metriken auf. Eine Einschränkung: `SAMPLE` ist winzig, es gibt kaum I/O zu sparen, und die CPU dominiert.
- **Zwei der vier Indexe machen die Arbeit.** `IDX2612101417120` allein spart 34,13 Prozent CPU. Zusammen mit `IDX2612101417270` sind es 48,38 Prozent, und alle vier Indexe kommen nur auf 49,76 Prozent. Der dritte und vierte Index bringen zusammen etwa einen Prozentpunkt. Genau diese Information liefert `db2advis` nicht.
- **Die Gewichtung zählt.** `IDX2612101418220` auf `SALES` spart ungewichtet 13,41 Prozent CPU, gewichtet aber nur 0,03 Prozent, weil sein Statement einmal läuft und das erste 1000 Mal. `IDX2612101417540` zeigt denselben Effekt: ungewichtet 10,61 Prozent, gewichtet 1,34 Prozent.
- **Einzelverbesserungen und Gesamtwert.** In diesem Beispiel addieren sich die einzelnen CPU Ersparnisse fast genau zum Gesamtwert (34,13 + 14,26 + 1,34 + 0,03 = 49,76 Prozent). Das ist keine Regel. Darum gibt es den Hinweis in der Ausgabe und die Kombinationen.
- **Die Kombinationen.** Jeder empfohlene Index kann die Komplexität der Analyse erhöhen. Wenn man alle Indexkombinationen und den Lauf ohne Indexe zusammennimmt, kommt man auf 2^n (n = Anzahl der Indexe) Durchläufe, in denen die Statements der Eingabedatei kompiliert werden müssen. Bei 3 Indexen sind das 8 Durchläufe, bei 5 schon 32 und bei 10 Indexen 1024.

### Was das Skript dir nicht sagen kann

Ich möchte die Grenzen klar benennen:

- **Alles ist geschätzt.** Die Kosten kommen vom Optimizer und aus geschätzten Statistiken der virtuellen Indexe. 90 Prozent weniger Timerons sind nicht 90 Prozent weniger Laufzeit.
- **Nur die Statements zählen, die du ihm gibst.** Das Skript weiß nicht, inwiefern ein Index deine INSERT, UPDATE und LOAD Performance beeinflusst.
- **Parameter Marker und Host Variablen.** Statements werden ohne echte Werte kompiliert. Hängt der echte Plan von den Werten ab, kann die Bewertung besser oder schlechter aussehen als die Realität.
- **Kombinationen wachsen schnell.** Bei n Indexen gibt es 2 hoch n Kombinationen. Darum gibt es das Limit und die Rückfrage. Bei komplexen Statements im Workload kann eine solche Analyse sonst spürbare Last auf das System bringen.
- **Nicht jedes Problem ist ein Indexproblem.** Manchmal ist die Antwort ein umgeschriebenes Statement, und das findet keine Indexanalyse.
- **Setup und Umgebung.** Die Explain Tabellen müssen existieren, das Skript legt sie nicht an. `-u` fragt das Passwort am Terminal ab und funktioniert deshalb nicht in Cron oder Batch Jobs. Das Skript ändert nur seine eigenen Zeilen in `ADVISE_INDEX` und meldet aktive Zeilen anderer User, ohne sie zu ändern.
- **Was das Skript selbst verändert.** Nur zwei Dinge: die Zeilen, die Db2 in jedem Durchlauf implizit in die Explain Tabellen schreibt (das Skript löscht sie nie, die Explain Tabellen wachsen also mit jedem Lauf), und das explizite `UPDATE ... ADVISE_INDEX SET USE_INDEX`. Es legt keinen Index an und ändert kein anderes Objekt. Alles andere, was mit deiner Datenbank passiert, kommt von den Statements in deiner Workload Datei, siehe die Warnung oben.
- **Nur was ich getestet habe.** Ich habe das Skript unter Db2 11.5.9 entwickelt und getestet, mit der `SAMPLE` Datenbank und einem kleinen Workload. Andere Versionen oder große Produktions Workloads habe ich nicht getestet.

### Was ich aus dem Projekt mitnehme

Mit Claude Code ist das Entwickeln sehr effizient gewesen, **weil ich den Ablauf kannte**. Ich wusste, was in welcher Reihenfolge passieren muss, welche Tabellen was enthalten und wie das Ergebnis aussehen soll. Diesen Ablauf habe ich Claude in klaren Schritten mitgegeben und den Code daraus generieren lassen. Hier hilft KI am meisten: Idee und Architektur kommen von jemandem, der das Thema versteht, das Tippen und die Details werden delegiert.

Für die Planung habe ich den `grill-me` Skill genutzt. Claude hat mich zu meinem Plan befragt und Lücken gefunden: Was passiert mit alten Zeilen in `ADVISE_INDEX`, wie ordnet man Pläne und Statements zu, was macht man mit doppelten Empfehlungen, wie gewichtet man Statements. Ich habe die Fragen beantwortet, die Lücken wurden also mit meinen Entscheidungen geschlossen, und Claude hat sich nichts ausgedacht. Das ist mir wichtig: Wenn ich eine Information nicht mitgegeben habe, entscheidet nicht die KI, sondern ich.

Wenn du das Skript ausprobierst, freue ich mich über Feedback und über Fälle, an die ich ggf. nicht gedacht habe.

> [!warning] Haftungsausschluss
> Ich übernehme keine Verantwortung, falls bei der Nutzung des Skripts Änderungen an deinem System durchgeführt werden, die nicht beabsichtigt waren.
>
> Teste alles vorher in nicht produktiven Systemen!

Alle Aussagen in diesem Beitrag gelten für Db2 Version 11.5.9.
