# Community sources

The living list of *discussion* sources for the **Community pulse** section — forums, link
aggregators, Q&A sites, and chat/messenger channels where people actually argue about
databases. Distinct from `sources.md` (which lists publishers of articles/releases); this file
lists places where *conversation* happens.

Priority is scan order (P1 = every week, P2 = most weeks, P3 = sample/opportunistic).
Access tier tells you whether it can be scanned without an account:

- `[public]` — readable with web fetch / search, no login. Scan these.
- `[js]` — public but client-rendered; use the in-browser reader, not a plain fetch.
- `[auth]` — needs an account / invite / bot membership. **Not auto-scannable today** — kept
  here so we add it the moment a connector or credential exists. Do not fabricate its content.

## Upkeep rules (run every week)

1. **Rank by engagement.** A thread earns a spot by how much real discussion it drew
   (HN points + comments, Reddit upvotes + comments, SE votes/answers), not by mere existence.
2. **Dedupe against the rest of the digest.** If a thread is just people reacting to an article
   already listed above, fold it in / skip it. The Community pulse is for discussion that is
   itself the story (debates, war stories, "wait, does Postgres really do X?").
3. **Discover.** Each run, spend a little effort finding *new* active DB communities —
   a fresh subreddit, a Discourse forum, a public Telegram channel, a Matrix room, a Discord
   that opened public logs. Add keepers below with date, access tier, and a one-line reason.
4. **Prune.** If a listed source shows no database activity in ~3 months, is gone, or has turned
   into pure self-promotion, **move it to the Retired log** at the bottom (with date + reason).
   That removes it from the weekly scan but records it so it isn't blindly re-added next week.

---

## Forums & link aggregators

- **Hacker News** — search the week's DB threads and rank by points/comments; query `postgres`,
  `postgresql`, `database`, `sql`, `duckdb`, `clickhouse`, `sqlite`, `mysql`. Best signal-to-noise
  for cross-engine debate. `[public]` (Algolia API: hn.algolia.com). P1.
- **Lobsters — databases tag** — smaller, higher-signal than HN; good for systems/internals.
  `[public]` https://lobste.rs/t/databases . P2.
- **r/PostgreSQL** — the main Postgres subreddit; sort Top / This Week. `[js]`
  https://www.reddit.com/r/PostgreSQL/top/?t=week . P1.
- **r/SQL** — broader SQL Q&A and discussion; filter heavily. `[js]`
  https://www.reddit.com/r/SQL/top/?t=week . P2.
- **r/Database** — general DB talk; smaller, noisier. `[js]`
  https://www.reddit.com/r/Database/top/?t=week . P3.
- **r/dataengineering** — pipelines/warehouses; lots of vendor noise, occasional gold. `[js]`
  https://www.reddit.com/r/dataengineering/top/?t=week . P3.
- **r/mariadb** — effectively an official channel: the MariaDB Foundation posts its monthly newsletter
  and community polls there. Low volume, high signal per post. `[js]` https://old.reddit.com/r/mariadb/ . P3.
- **r/DuckDB** — steady on-topic posting, low comment counts; mostly a discovery feed, but produced its first
  pulse-grade thread on 2026-10-12 (single-node DuckDB vs Trino at 10 TB, 94 pts). `[js]` https://old.reddit.com/r/DuckDB/ . P3.
- **r/MySQL** — 49k subscribers; thin weeks are normal, but the list otherwise covers MariaDB and has no
  MySQL-proper community at all. `[js]` https://old.reddit.com/r/MySQL/ . P3.
- **r/SQLServer** — added 2026-11-23 after two "checked, not added" passes (10-19, 11-09): this week carried the
  strongest commercial-engine practitioner thread anywhere (dropping nightly index rebuilds, 41 comments, Brent Ozar
  in-thread), and a Microsoft PM runs a weekly "Friday Feedback" on optimizer/statistics changes. Tool/AI launch
  posts still common — filter. `[js]` https://old.reddit.com/r/SQLServer/ . P3.

## Q&A

- **DBA Stack Exchange** — "hot this week" surfaces real operational puzzles and surprising
  answers. `[public]` https://dba.stackexchange.com/?tab=week . P2.
- **Stack Overflow — [postgresql] / [sql]** — high volume, mostly routine; sample only for a
  question that blew up or got an authoritative answer. `[public]`
  https://stackoverflow.com/questions/tagged/postgresql?tab=Week . P3.

## Chat & messengers

- **PostgreSQL community Slack** — postgresteam.slack.com (join via https://postgres-slack.org).
  High-signal real-time talk. `[auth]` — needs invite; not auto-scannable yet. P-.
- **PostgreSQL Discord** — public server but reading history needs membership/bot. `[auth]`. P-.
- **MariaDB Foundation Zulip — `general`** — **publicly readable without login** (verified 2026-09-14 by
  reading a day's traffic). A live feed of MariaDB/InnoDB *development* — MDEV tickets, force-pushed PRs,
  JIRA bot filings — which is the register this digest wants and which no subreddit provides. Only a
  subset of channels is browsable logged-out; `general`, `Buildbot`, `JIRA` and `GitHub - MariaDB Server`
  are. `[js]` https://mariadb.zulipchat.com/#narrow/channel/118759-general . P2.
- **MariaDB JIRA REST** — `jira.mariadb.org/rest/api/2/search?jql=…`, readable without login; exact `created`
  timestamps, reporters and components for the MDEV numbers the Zulip bot mentions. Companion to the Zulip feed
  (2026-10-05: six optimizer wrong-result reports from one reporter in one night). `[public]` P3.
- **`t.me/clickhouse_ru`** — 11,237 members, clearly the most active Russian-language ClickHouse venue,
  but it is a **group, not a channel**: `t.me/s/` redirects to the join page, so content is unreadable
  without membership. `[auth]` — listed so it is not re-discovered every run. Never fabricate its
  content. P-.
- **#postgresql on Libera.Chat (IRC)** — public channel, but no reliable public web archive.
  `[auth]` (effectively). P-.
- **Public Telegram channels** — readable without login via the web preview
  `https://t.me/s/<channel>`. None pinned yet — **discover and add** the ones worth following
  (English and Russian-language Postgres/DBMS channels). `[public]` once a channel is named. P2.

---

## Discovery log

_Real source finds only — access technique lives in references/fetching.md instead. Cap: 15
most-recent entries; older ones roll off (git history has the rest)._
- (2026-09-21) **DBA SE watch-tag `polardb`:** six PolarDB/IMCI questions landed 09-14→09-20 (IDs 350768,
  350769, 350771, 350775, 350777, 350778), all from 21–31-reputation accounts, all zero answers. Reads as
  a seeding campaign rather than organic traffic — track the tag precisely so it can be filtered out.
- (2026-09-21) **Reddit access note:** batching subreddit `.json` calls with `credentials:'omit'` fails
  wholesale ("Failed to fetch"); same-origin relative-path fetches with a ~900 ms gap between them work.
- (2026-09-28) **r/databasedevelopment went silent** — zero posts in the Sep 21–27 window (third thin week running). Keep for discovery one more month; retire if October stays empty.
- (2026-10-05) **r/databasedevelopment retirement watch cancelled** — 9 posts in the Sep 28–Oct 4 window (SQL Server columnstore internals series, a join-ordering post, a Postgres WAL decoder), ≤1 comment each. Discovery P1, still no pulse value. MariaDB JIRA REST added (see Chat & messengers). DBA SE `polardb` seeding did not recur (0 questions).
- (2026-10-12) Thin week for Postgres on HN (no Postgres story above 6 pts); the pulse came from Reddit. **r/vectordatabase** on retirement watch: ≤1 comment per post, mostly crossposts and vendor releases — retire in November if unchanged. Noted one account posting the same templated question to three subs and low-history accounts pushing "use MariaDB instead" in r/PostgreSQL — report discussions, not framing. MariaDB Zulip logged-out view showed only the last ~2 days (message API hung). No new communities found.
- (2026-10-19) Biggest DB threads came from HN (local NVMe vs network storage; The Register's PG19-delay piece) plus one r/Database war story. Checked and not added: r/SQLServer (SQL-Server-only, AI-themed top thread), r/Supabase (product support), r/oracle (ERP), r/learnSQL (beginners), r/dbadmin (empty). r/ClickHouse still drifting promotional (2 of 6 posts are staff reposts) — recheck in November.
- (2026-10-26) Window Oct 19–25. The week's DB debate was HN's pgrust/ClickBench thread (193 pts, 160 comments); DuckDB 2.0 and rqlite's history also passed 60 comments. Reddit was thin: apart from a resubmission of last week's Register story, no Postgres thread passed 22 comments. **r/databasedevelopment had zero posts in the window** (newest 10-17) — retire if November stays empty. r/ClickHouse: 1 of 6 posts a staff repost (improving; November recheck stands). The same few accounts posted long templated replies within minutes across r/PostgreSQL, r/mysql and r/Database, and HN users flagged bot comments on the recovery_prefetch thread — report substance, don't count them as independent practitioners. HN Algolia returned only ~25 `postgres` title/url hits; cross-check hntoplinks (documented in fetching.md) when a week looks this thin. No new communities found.
- (2026-11-02) Window Oct 26–Nov 1. The week's two DB debates were Robert Haas's "Postgres 19 is late" repost on HN (297 pts, 196 comments by Monday; an AI-assisted bug hunter listed seven wrong-result/serializability threads he filed this summer) and **Jepsen's ParticleDB report on Lobsters (147 pts, 42 comments — the biggest Lobsters DB thread this list has seen; aphyr answered questions in-thread)**. Everything else was thin: no other HN DB story passed 40 comments, no Postgres Reddit thread passed 28, and DBA SE had **12 questions in the whole week**. r/ClickHouse: 5 posts, 0 staff blog reposts but 4 of 5 tool/vendor launches and no discussion — still no organic practitioner thread; keep on watch. One account (`diagraphic`) posted templated "when did X stop being enough / what's painful about sync" prompts to r/PostgreSQL and r/mysql the same day (28 and 37 comments); another (`drrtuy-b`) cross-posted one MariaDB article to three subs — report substance, not framing. **DBA SE seeding moved from `polardb` to `dolphindb`**: three zero-answer questions from reputation-1 accounts (350929, 350935, 350951) — track the tag. Checked and not added: **programming.dev/c/postgresql (Lemmy)** — 2,280 subscribers, ~40 monthly actives, ~2 link posts a month with ≤3 comments; lemmy.ml/lemm.ee postgresql communities are dead. Access: a Lobsters story's `.json` can't be fetched from the `/t/databases.json` page — read the story page DOM; HN item pages render fine in Control_Chrome for point/comment counts.
- (2026-11-09) Window Nov 2–8. Thin week: the only DB thread past 100 comments was HN's PostHog-off-DuckDB post (187 pts, 119 comments; the author answered in-thread). Reddit's best were an advisory-lock-vs-`idle_in_transaction_session_timeout` war story (r/PostgreSQL, 11 comments, LLM-drafted by the author's admission — the replies carried the substance) and r/SQL's CTE-vs-temp-table thread (42 comments). r/databasedevelopment: 2 posts (Nov 3) — retirement watch continues to December. r/ClickHouse retired (see Retired). DBA SE: 5 questions all week; the `polardb` seeding pattern recurred (350962). Re-checked and still not added: r/sqlite (6 posts, max 2 comments), r/SQLServer (mostly tool/AI launches). HN Algolia returned only 555 stories ≥30 pts for the whole week — cross-check hntoplinks when a week looks this thin. No new communities found.
- (2026-11-16) Window Nov 16–22, PG19 GA week. Biggest DB threads were HN (PG19 release notes 398 pts; Zerodha SQLite blob store 286/72; Valkey skiplist→B+ tree 204/74 with antirez in-thread) and r/SQLServer's index-rebuild thread — r/SQLServer added at P3 (see Forums). r/databasedevelopment: 3 posts, max 6 comments — watch continues to December. DBA SE `dolphindb` seeding recurred (351013, 352014, 352015). Reddit account `Discordbothost` left short templated answers in 6+ threads across four subs (looks automated — weigh its replies at zero). Re-checked, not added: r/sqlite, r/redis, r/valkey, r/dbadmin. WikiCFP refused connections this run.
- (2026-11-30) Window Nov 23–29, Thanksgiving week and thin: no HN DB thread passed 66 comments (PG 18→19 upgrade guide 133/66, folded into its article item; Minipg 301/47, a repeat of last week's story). Reddit carried the pulse: MongoDB→Postgres crosspost (r/PostgreSQL 57 + r/Database 38 comments), PDFs-in-bytea (46), r/mysql's 1 TB utf8mb4 conversion (19) and r/SQLServer's 347 ms tuning thread (25, Brent Ozar in-thread) — both subs keep earning slots. r/databasedevelopment had 1 post (Nov 23–29); December retirement decision due next run. Automated-looking repliers `Discordbothost` and `MongooseWonderful198` recur across r/PostgreSQL, r/SQL, r/mysql — weigh at zero. DBA SE `polardb`/`dolphindb` seeding continued (352023, 352037, 352041). TiDB's Discourse (`ask.pingcap.com`) probe didn't load — retry. No new communities found.
- (2026-12-07) Window Nov 30–Dec 6, thin: no HN DB thread above 45 comments (dates/times in SQL 44/45; Circleback pgvector→Rust 71/34, folded into its article item); Lobsters' SQLite "last human release" thread (48/16) also folded. Pulse led by r/Database's schema-regret thread (115 comments). DBA SE: 9 questions. No new communities found; TiDB Discourse (`ask.pingcap.com/latest.json`) hung for the second run in a row — treat as unreachable for now. Templated repliers (`Discordbothost`, `sereikis`) given zero weight.
- (2026-12-14) Window Dec 7–13, thin: no HN DB thread above 31 comments (ClickHouse witness-replica sync replication 116/31, folded into its article item; Snowflake PG19 JIT default 52/17 published as a pulse item since the post itself was a rehash). Pulse led by r/dataengineering's DuckDB-over-Iceberg migration thread (87 comments) and r/SQL's raw-SQL-vs-ORM thread (120); r/SQL's two largest threads (SQL in CAPS 149, UPDATE-without-WHERE 81) dropped as thin. **r/databasedevelopment: zero posts in the window** — retirement candidate if December stays at ≤3/week. Lobsters /t/databases: 4 in-window stories, max 3 comments. DBA SE: 9 questions; the `polardb` tag recurred (352082, rep-77 asker) with substantive answers. No new community sources found.
- (2026-12-21) Window Dec 14–20. Two big HN threads: CockroachDB taking its source (and Pebble) private (461 pts, 278 comments) and Redis's GitHub/CI breach (357/138 plus 434/106), both folded into their article items. Lobsters' Buildkite partial-index incident thread had the PIR author in-thread; r/SQLServer earned its slot again (Dec 8 update breaking replication, Brent Ozar in-thread). r/PostgreSQL's top post (PgBouncer "md5" bypass, 437 upvotes) linked an AI "synthetic reporter" site — link the release notes instead. **r/databasedevelopment: 3 posts, all ≤4 comments — retired (see Retired).** DBA SE: 8 questions; `dolphindb` seeding recurred (353111, 353112). old.reddit blocked the session after ~30 calls — space calls further apart. No new communities found.
- (2026-12-28) Window Dec 21–27, Christmas week and the thinnest yet: no HN DB thread above 8 comments (top "database" hits were AI-model stories; two launch posts had seeded-looking replies). Lobsters' WHERE-simplification thread (32/9) was the only pulse item. **Reddit not scanned** — Claude Browser refuses reddit.com outright and Control_Chrome could not be pinned to a tab in an unattended run. DBA SE: 7 questions; `polardb` (353125) and `dolphindb` (353126) seeding both recurred. No new communities found.

## Retired (removed from weekly scan)

_When a source goes dead/dormant/promotional, move it here with date + reason so it isn't
re-added by mistake. Populated by the quarterly source review in SKILL.md ("Keeping the skill
healthy") once an outlet reaches `[dormant]`, or immediately when a source is confirmed
dead/gone outside that cycle._
- **(2026-09-14) r/CockroachDB** — zero posts in the trailing week; `top.json?t=week` returned an empty
  listing. Dormant; dropped from the sweep.
- **(2026-09-14) r/dbt** — zero posts in the trailing week. Dormant; dropped from the sweep.
- **(2026-09-14) `t.me/tantorlabs`** — created 2022-11-11, **2 subscribers, zero posts ever**. Recorded so
  it is not "discovered" again.
- **(2026-09-14) Checked, too quiet to justify a weekly slot (not retired, just not added):** r/sqlite
  (11 posts/week, max 7 comments), r/cassandra (2 posts all week), r/mongodb (5 posts, max 5 comments).
- **(2026-10-19) r/vectordatabase** — second consecutive week at ≤4 comments per post (13 posts, mostly vendor
  releases, crossposts and a repeated vendor question). Promotional/low-signal; dropped from the sweep.
- **(2026-11-09) r/ClickHouse** — November recheck: 4 of 5 in-window posts were staff blog reposts or a vendor announcement; the only organic thread drew 4 comments, and nothing has passed 5 comments since the 10-12 schema-migration thread. Promotional; dropped from the sweep (ClickHouse discussion stays visible via HN/Lobsters).
- **(2026-12-21) r/databasedevelopment** — December stayed at ≤3 posts a week (2, 0, 3) with no post above 6 comments since October; its discovery links reliably reappear on HN and Lobsters. Dropped from the sweep.
