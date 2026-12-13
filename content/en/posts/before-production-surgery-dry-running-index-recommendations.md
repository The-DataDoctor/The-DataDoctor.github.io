---
title: "Before production surgery: dry-running index recommendations"
date: 2026-12-13
draft: true
translationKey: "index-advise"
slug: "before-production-surgery-dry-running-index-recommendations"
tags: ["Db2", "Performance", "Indexes", "Automation"]
categories: ["Prescriptions"]
summary: "db2advis tells you how much all recommended indexes help together. A shell script that rates every index on its own, by timerons, I/O and CPU."
---
You ran `db2advis`, it recommends five indexes, and it promises that your workload gets 80 percent cheaper. Do you create all five?

Creating indexes in a production database is surgery on the open heart: it costs space, it slows down writes, and building an index on a large table takes time. This post is about a small shell script that lets you rehearse the operation first. It rates every recommended index on its own, in combination if you want, and shows what happens to I/O and to CPU. German version: [Deutsche Fassung](/de/posts/vor-der-operation-am-offenen-herzen-index-empfehlungen-virtuell-testen/).

## The idea and the problem

Index analysis sounds simple: find the expensive statements, ask the advisor, create what it recommends, done. In practice there are two traps.

**An index is not free, and it does not only help I/O.** The obvious effect of a good index is less I/O, because Db2 reads fewer pages. But an index changes the plan, and a different plan can also change the CPU cost of a statement, in both directions. An index that saves I/O can still make a statement more expensive on the CPU side. If your system is CPU bound, that matters. On top of that, every index costs disk space and slows down inserts, updates, deletes and loads.

**`db2advis` only tells you the sum.** The advisor recommends a set of indexes and reports the improvement for the whole set. It does not tell you which of the five indexes is responsible for the gain. Often one or two indexes deliver almost everything, and the rest add very little or even hurt. You pay for all five, with disk space and maintenance, and you cannot see which ones you could have skipped.

What I wanted instead: a table that says "index A alone saves this much, index B alone saves this much, A and B together save this much", split into I/O and CPU, without creating a single real index.

> [!note] Background: db2advis, explain modes and timerons (you can skip this box if you know them)
>
> **`db2advis`** is the Db2 index advisor. It takes SQL statements, lets the optimizer search for indexes that would make them cheaper and writes the recommendations out. The same function is available through the explain mode `RECOMMEND INDEXES`, which writes the information into the explain tables, and that is exactly the mode the script uses.
>
> **Explain modes** are a special register. With `SET CURRENT EXPLAIN MODE <mode>` the optimizer compiles explainable statements (`SELECT`, `VALUES`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`) but does not execute them (careful, this is not true for every statement type, see the warning in the next section), and writes what it found into the explain tables. Three modes are important here:
> - `EXPLAIN`: compile and store the access plan with the real, existing indexes.
> - `RECOMMEND INDEXES`: additionally let the optimizer recommend indexes that may help, and store them in the table `ADVISE_INDEX`.
> - `EVALUATE INDEXES`: compile again, but pretend that the indexes marked in `ADVISE_INDEX` exist. These virtual indexes use statistics that Db2 estimates, nothing is created.
>
> **Timerons** are the unit in which the optimizer measures the cost of a plan. A timeron mixes CPU, I/O and a bit of network into one number. It is not a time and it does not translate into seconds. I like to call them "IBM credits": the optimizer's play money, useful to compare two plans of the same statement, useless as a measurement of real runtime.

## The approach

The idea is not new. Parts of my implementation are based on a talk by **Marcel Scheibe**, "From Index Surprise to Index Advise", which he gave in 2020 at a German Db2 user group. He shows how to stop trusting the sum and instead evaluate the advisor's recommendations systematically with virtual indexes. The script is my implementation of that idea, and it goes further than what the talk describes.

The flow:

1. **Read the workload.** The script takes a file with SQL statements. Each statement can have a weight, how often it theoretically runs. Explainable statements (`SELECT`, `VALUES`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`) are only compiled, not executed. For other statement types see the warning below the list!
2. **Baseline.** Compile all statements with `EXPLAIN` and store the costs of every statement. The costs come from the `RETURN` operator of each plan. You find it in the table `EXPLAIN_OPERATOR` (`OPERATOR_TYPE = 'RETURN'`), in the columns `TOTAL_COST`, `IO_COST` and `CPU_COST`. Through the table `EXPLAIN_STATEMENT` you can link statements to their plan.
3. **Recommendations.** Compile all statements again with `RECOMMEND INDEXES`. The advisor writes its suggestions into the table `ADVISE_INDEX`: table, columns (`COLNAMES`), uniqueness, estimated size (`NLEAF`).
4. **All indexes together.** Set `USE_INDEX = 'Y'` for all recommended rows in `ADVISE_INDEX`, compile with `EVALUATE INDEXES`. This is the number `db2advis` gives you too.
5. **Every index alone.** For each recommended index, set `USE_INDEX = 'Y'` for only this one row, compile again with `EVALUATE INDEXES`, and determine the costs.
6. **Combinations, optional.** For two, three or more indexes at once, repeat the step above for every combination. You decide how far this goes with a parameter.
7. **Report.** Compare the cost of every pass with the baseline: total cost, I/O cost and CPU cost, each as difference and as percent, weighted and unweighted. The result is a SQL file. All evaluations are contained as SQL comments, and only the `CREATE INDEX` statements are uncommented lines.

The script switches the `USE_INDEX` flags back to `N` at the end, so the advise rows are not left active.

> [!danger] Warning: explain mode does not protect you from DDL
> You might assume that in an explain mode nothing is executed. That is **wrong for most statements that change the database**. I tested this on Db2 11.5.9 with `SET CURRENT EXPLAIN MODE EXPLAIN`:
>
> | Statement | Db2 message | Really executed? |
> |---|---|---|
> | `CREATE TABLE` | `DB20000I` (successful) | yes, the table was created |
> | `ALTER TABLE ... ADD COLUMN` | `DB20000I` | yes, 2 columns added |
> | `DROP TABLE` | `DB20000I` | yes, the table was gone |
> | `CREATE INDEX` | `DB20000I` | yes, the index was created |
> | `CREATE VIEW` | `DB20000I` | yes, the view was created |
> | `COMMENT ON TABLE` | `DB20000I` | yes, the comment was set |
> | `GRANT SELECT ... TO PUBLIC` | `DB20000I` | yes, the privileges were granted |
> | `TRUNCATE TABLE ... IMMEDIATE` | `DB20000I` | yes, the table was emptied |
> | `INSERT` / `UPDATE` / `DELETE` | `SQL0217W` | no, data unchanged |
>
> Only explainable statements are compiled without being executed (the warning `SQL0217W` tells you so): `SELECT`, `VALUES`, `INSERT`, `UPDATE`, `DELETE` and `MERGE`. The table above does not cover `VALUES` and `MERGE`. DDL and similar statements (also `REVOKE`, for example) run for real, and they are committed at once. Db2 reports success as if nothing special happened.
>
> **The script does not check this.** It only notices that something is wrong after the first pass, when the number of plans does not match the number of statements. By then the harmful statement has already been executed. **Put only explainable statements into the workload file**, and check the file before every run.

## The implementation

I built the script with the help of **Claude Code**. I know the process and wrote parts of the script myself. Everything Claude wrote I double checked. I take responsibility for the script, not Claude.

The most complex thing Claude built is not the functionality of the script. The flow above is a loop around a few `SET` and `UPDATE` statements. The most complex thing from Claude is the **common table expression for the report at the end**: it pulls the costs of every pass out of the explain tables, pivots them into the three metrics, calculates differences and percentages, weights them with the statement frequencies, ranks the indexes by saving, builds the `CREATE INDEX` statement from `COLNAMES` and prints everything as aligned rows. The report logic lives completely in SQL, and the shell only runs the passes and prints the result. I specifically handed the formatting of the output over to Claude.

A few things that were not obvious:

- The `db2` command must not run inside `$( ... )` from a shell function, because the subshell created this way does not inherit the Db2 connection of its creating process. Output goes through temporary files instead.
- Each explain pass is identified by a time window. The script checks that every statement has exactly one plan in the window and stops if the count is wrong.
- The password for `-u` is read from the terminal and passed to Db2 through a file with restricted rights, not on the command line. This file is deleted again right after connecting to the database!

The script and a short README are here: {{REPO_URL}}

## Result and conclusion

Here is a real run against the `SAMPLE` database (created with `db2sampl`) on Db2 11.5.9. The input file contains four statements. A `--#SET FREQUENCY` line sets the weight of the statements that follow it, here 1000, 50 and 1 executions (see the warning below). These are `SELECT` statements, so they are only compiled and not executed:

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

> [!warning] Watch out: `--#SET FREQUENCY` is not per statement
> A `--#SET FREQUENCY` line applies to **all following statements** until the next `FREQUENCY` line. In the workload above the second statement has no `FREQUENCY` line of its own, so it is also weighted with 1000. The weights are therefore 1000, 1000, 50 and 1. If you want a statement to run once, you need a `--#SET FREQUENCY 1` line in front of it, in case you have set another frequency before. Without any `FREQUENCY` line, the default weight is 1.

This call is an example that limits the combinations to up to 5 indexes. Only 4 indexes were recommended, so the script reduces the value to 4. From 3 indexes per combination on it warns about the number of additional passes and wants a confirmation:

```
$ ./index_advise.sh -d sample -i ../../sql/index_advise_sample_workload.sql -c 5
-- index_advise.sh  database=sample  input=../../sql/index_advise_sample_workload.sql  2026-12-10 14:17:10
-- explain schema: SYSTOOLS   statements: 4
-- NOTE: -c 5 reduced to 4 (number of recommended indexes)
-- WARNING: -c 4 with 4 indexes: 11 combinations = 11 additional passes over 4 statements. This can take a long time.
-- Type yes to continue: yes
-- (confirmed interactively)
```

The confirmation is asked interactively. For use in scripts I added a deliberately long confirmation parameter, `-yesToCombinationWarning`.

The output has three parts. First the total improvement with all recommended indexes. Except for the distinction between weighted and unweighted, it corresponds to the output of db2advis. Then every single index, ordered by the biggest weighted timeron saving, followed by its `CREATE INDEX`. The comment on the `CREATE INDEX` also contains an estimated size of the index. Surprisingly, this partly differs from the db2advis figures. Then the combinations of two, three and four indexes, in the same format. The output below is shortened: all four single indexes are there, of the combinations only the best one per size. Shortened places are marked with `[...]`.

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

The column headers and the three metric lines repeat for every block. I left the repeated headers out here. In the full output every block has them.

### How to read this

- **Timerons hide the truth.** The total improvement is -0.13 percent in timerons, I/O does not change at all, but the weighted CPU cost drops by 49.76 percent. If you only looked at the timerons, you would call these indexes useless. This is exactly why the script splits the cost into the three metrics. A word of caution: `SAMPLE` is tiny, so there is hardly any I/O to save, and CPU dominates.
- **Two of the four indexes do the work.** `IDX2612101417120` alone saves 34.13 percent CPU. Together with `IDX2612101417270` it is 48.38 percent, and all four indexes only reach 49.76 percent. The third and fourth index add about one percentage point between them. That is the information `db2advis` does not give you.
- **Weighting matters.** `IDX2612101418220` on `SALES` saves 13.41 percent CPU unweighted, but only 0.03 percent weighted, because its statement runs once while the first one runs 1000 times. `IDX2612101417540` shows the same effect: 10.61 percent unweighted, 1.34 percent weighted.
- **Single improvements and the total.** In this example the single CPU savings add up almost exactly to the total (34.13 + 14.26 + 1.34 + 0.03 = 49.76 percent). That is not a rule. That is why there is the note in the output, and the combinations.
- **The combinations.** Every recommended index can increase the complexity of the analysis. If you take all index combinations and the run without indexes together, you get 2^n (n = number of indexes) passes in which the statements of the input file must be compiled. With 3 indexes that is 8 passes, with 5 already 32 and with 10 indexes 1024.

### What the script cannot tell you

I want to be clear about the limits:

- **Everything is estimated.** The costs come from the optimizer and from estimated statistics of virtual indexes. A saving of 90 percent in timerons is not 90 percent less runtime.
- **Only the statements you give it count.** The script does not know to what extent an index affects your INSERT, UPDATE and LOAD performance.
- **Parameter markers and host variables.** Statements are compiled without real values. If the real plan depends on the values, the evaluation can look better or worse than reality.
- **Combinations grow fast.** With n indexes there are 2 to the power of n combinations. That is why there is the limit and the prompt. With complex statements in the workload, such an analysis can otherwise put a noticeable load on the system.
- **Not every problem is an index problem.** Sometimes the answer is a rewritten statement, and no index analysis will find that.
- **Setup and environment.** The explain tables must exist, the script does not create them. `-u` asks for a password on the terminal, so it does not work in cron or batch jobs. The script only touches its own rows in `ADVISE_INDEX` and reports active rows of other users without changing them.
- **What the script itself changes.** Two things only: the rows Db2 writes implicitly into the explain tables in every pass (these rows are never deleted by the script, so the explain tables grow with every run), and the explicit `UPDATE ... ADVISE_INDEX SET USE_INDEX`. It does not create any index and changes no other object. Everything else that happens to your database comes from the statements in your workload file, see the warning above.
- **Only what I tested.** I developed and tested the script on Db2 11.5.9, with the `SAMPLE` database and a small workload. I did not test it on other versions or on large production workloads.

### What I take away from the project

Building this with Claude Code was very efficient, **because I knew the process**. I knew what had to happen, in which order, which tables hold what, and what the result should look like. I gave Claude this flow in clear steps and let it generate the code. This is where AI helps most: the idea and the architecture come from a person who understands the topic, the typing and the details are delegated.

For the planning I used the `grill-me` skill. Claude interviewed me about the plan and found gaps: what happens with old rows in `ADVISE_INDEX`, how to match plans and statements, what to do with duplicate recommendations, how to weight statements. I answered the questions, so the gaps were closed with my decisions and Claude did not make anything up. That matters to me: if I did not provide a piece of information, the AI does not decide, I do.

If you try the script, I would be glad about feedback and about cases I may not have thought of.

> [!warning] Disclaimer
> I take no responsibility if using the script makes changes to your system that were not intended.
>
> Test everything in non-production systems first!

All statements in this post apply to Db2 version 11.5.9.
