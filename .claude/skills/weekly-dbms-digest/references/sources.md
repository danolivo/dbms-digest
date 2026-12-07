# Sources

The living source list for the weekly DBMS digest. Priority is a rough guide to scan order
(P1 = check every week, P2 = check most weeks, P3 = sample / opportunistic).
When you find a new high-signal source, append it under the right section with a one-line note
and a priority. When a source goes dormant or turns into pure marketing, mark it `[dormant]`
or `[mostly-marketing]` rather than deleting it, so it isn't re-added next week.

**Feed list:** the machine-readable RSS/Atom feeds scanned each run live in
`references/feeds.opml` (all languages; also importable into any feed reader). Keep it in sync
with this file — add confirmed feeds, drop dead ones.

**Outlet key.** For the source-yield ledger (SKILL.md step 7b), every outlet is identified by a
normalized key: the domain (`vondra.me`), or domain + path for a shared platform
(`dev.to/franckpachot`, `habr.com/ru/companies/postgrespro`). Normalize to lower-case, strip
`www.`, strip a trailing slash, strip `utm-*` params. The same post reached via an aggregator and
via its own site is one candidate keyed to the personal site, not the aggregator.

**Outlet class — required on every entry below.** Tagged `[solo]` / `[org]` / `[pipe]` right
after the name:
- `solo` — one author, one publication policy; a quarterly low-yield/dormant review (step "Keeping
  the skill healthy") applies directly.
- `org` — multi-author company/community blog; no single policy by construction (step 7 already
  says judge the substance, not the domain). The quarterly review applies only past a higher
  threshold, and the outcome is "split off the productive authors," not "retire."
- `pipe` — an aggregator, hub, newsletter, preprint feed, or forum (Planet PostgreSQL, HN,
  Lobsters, a Habr *hub* as a whole, arXiv, pgsql-hackers, pgsql-committers, Reddit, DBA SE):
  transport, not a publication. Excluded from the quarterly review entirely.
When you add a new source, add its class in the same edit — don't leave it for later. The
"New sources added (log)" section at the bottom holds only outlets still awaiting a class —
right now three (hexacluster.ai/blog, seedfa.st/blog, acadia.engineering/blog),
each a company blog with what looks like one steady author, so solo vs. org is the owner's call
to make. Resolve these before relying on a ledger row for them — there is no default-class
fallback in SKILL.md step 7b to fall back on.

## Aggregators & newsletters (start here — best fan-out)

- **Planet PostgreSQL** `[pipe]` — official community blog aggregator; the firehose of core contributors, vendors, and independents. P1. https://planet.postgresql.org/
- **Postgres Weekly** `[pipe]` — curated weekly Postgres newsletter (Cooperpress). Good signal, light on fluff. P1. https://postgresweekly.com/
- **DB Weekly** `[pipe]` — broader weekly database newsletter (Cooperpress). `[dormant]` — confirmed 2026-08-03: site banner says "360 issues – archives only", no longer published. Archive still browsable; do not re-add. https://dbweekly.com/
- **pganalyze "5mins of Postgres"** `[solo]` — was a weekly walkthrough of interesting Postgres content from the prior 7 days; effectively a pre-filtered digest, and for months the most reliable single blog-discovery aid here. `[dormant]` — confirmed 2026-09-14: the series has ended. Rebranded to the "Postgres in Production" deep-dive series (Parts 2–6, May→Aug 2026); newest dated post is still 2026-08-13 and no weekly episode landed in September, which is the condition the previous entry set for this call. `pganalyze.com/blog/rss.xml` now 404s — the feed URL needs rediscovering if the main blog is kept. **The weekly scan has lost its best fan-out aid**: step 2's direct blog sweep and step 6 discovery now carry that load. Demoted P1→P3 for the blog itself. https://pganalyze.com/blog
- **PostgreSQL News Archive** `[pipe]` — official project announcements (releases, CVEs). P1. https://www.postgresql.org/about/newsarchive/
- **Hacker News (front page, db filter)** `[pipe]` — sample for database/systems threads with real discussion. P2. https://hn.algolia.com/?query=postgres

## PostgreSQL blogs (primary)

- **Bruce Momjian** `[solo]` — core team; internals, community direction. P2. https://momjian.us/main/blogs/
- **Crunchy Data blog** `[org]` — frequently substantive engineering (e.g. Elizabeth Christensen, Craig Kerstiens). Judge per-post; skip the pure product posts. **Slowing (2026-09-21): newest post 2026-09-02, and the site footer's privacy link now points at snowflake.com — the Postgres engineering output has largely moved to the Snowflake engineering blog (see below).** P3. https://www.crunchydata.com/blog
- **snowflake.com — engineering, Open Source** `[org]` — where the ex-Crunchy Postgres writing landed post-acquisition (Elizabeth Garrett Christensen's Tom Lane interview, the PG19 release-status pieces). Filter the Core Platform / Gen AI categories out; the Open Source category is the Postgres one. Added 2026-09-21. P2. https://www.snowflake.com/en/blog/engineering/
- **commandprompt.com/blog (Joshua Drake)** `[solo]` — publishes a **weekly commit-level ledger** of REL_19_STABLE and master (commit counts, revert counts, the closing commit hash) plus real release notes for pgColumnar. The cheapest way to fact-check any "PG19 lost feature X" claim; best find of the 2026-09-21 run. Feed: `/blog/rss.xml` 404s, but the per-author feed https://www.commandprompt.com/rss/author/jd/category/postgres/ works (browser-confirmed 2026-10-12). P2. https://www.commandprompt.com/blog/
- **markwkm.blogspot.com (Mark Wong)** `[solo]` — TPC-E / DBT-5 benchmark work with published harnesses and result repositories (scale-factor sweeps on EC2). Appears on Planet but was never pinned here. Added 2026-09-21. P3. https://markwkm.blogspot.com/
- **vondra.me (Tomas Vondra)** `[solo]` — committer's own blog; low volume, but the posts are measurement-led (28 years of pgsql-hackers/commit-activity charts). Added 2026-09-21. P2. https://vondra.me/
- **hdombrovskaya.wordpress.com (Henrietta Dombrovskaya)** `[solo]` — low volume; the `pg_acm` author. Watch. Added 2026-09-21. P3. https://hdombrovskaya.wordpress.com/
- **pganalyze blog** `[org]` — query performance, planner, internals. P2. https://pganalyze.com/blog
- **EDB blog** `[org]` — enterprise Postgres, HA, migrations; filter heavily for marketing. P3. https://www.enterprisedb.com/blog
- **Timescale blog** `[org]` — time-series / analytics on Postgres; good patterns, watch for product push. P3. https://www.timescale.com/blog
- **Fujitsu (Fastware) Postgres blog** `[org]` — internals and feature deep-dives. P3. https://www.postgresql.fastware.com/blog
- **Microsoft Azure for PostgreSQL blog** `[org]` — sometimes solid internals; filter marketing. P3. https://techcommunity.microsoft.com/category/azuredatabases/blog/adforpostgresql
- **Postgres.ai blog** `[solo]` — DBLab, database branching, performance tooling. Was `[dormant]` (nothing 2026-04-08 → 2026-09); **alive again 2026-10-28** ("Dump/restore done. Now what?", a measured 1,400× restore→usable gap incl. 19rc1 on-access VM setting). URL scheme is now `/blog/YYYYMMDD-slug`. P3. https://postgres.ai/blog
- **PgDog blog (Lev Kokotov)** `[solo]` — pooler/sharding internals from the implementer; strong first-party rationale posts. P3. https://pgdog.dev/blog
- **boringsql.com (Radim Marek)** `[solo]` — reproducible Postgres internals deep-dives. P3 `[prio-unset]`. https://boringsql.com/
- **justatheory.com (David Wheeler)** `[solo]` — PGXN/extensions + Postgres↔ClickHouse interop. P3 `[prio-unset]`. https://justatheory.com/
- **event-driven.io (Oskar Dudycz)** `[solo]` — event sourcing / Postgres-as-event-store engineering. P3. https://event-driven.io/
- **pduzc.com (Zhang Chen)** `[solo]` — PostgreSQL data-recovery / file-forensics field reports (ransomware carve-out recovery, single-file-per-relation risk analysis); rare hands-on content, appears on Planet PostgreSQL. P3. https://pduzc.com/blog
- **launchbylunch.com (Sehrope Sarkuni)** `[solo]` — pgjdbc maintainer's blog; primary source for the new pg-java JVM driver (repo under the pgjdbc org). P3. https://launchbylunch.com/
- **vvka-141.github.io/pgmi/articles/ (Alexey Evlampiev)** `[solo]` — schema-migration mechanics: lock queues, transaction boundaries, `CREATE INDEX CONCURRENTLY`'s two different refusals. Tool-adjacent (pgmi) but the reasoning is about Postgres. **Caveat (2026-09-14): none of the nine articles carries a publication date anywhere on the index or the article pages**, so this source cannot be placed in a week’s window — it is effectively unusable for a dated digest until that changes. P3. https://vvka-141.github.io/pgmi/articles/
- **byteofdev.com (Jacob Jackson)** `[solo]` — occasional but high-effort systems stunts (this week: an LLM behind the Postgres wire protocol, with real storage APIs underneath). Sample, don't subscribe blindly. P3. https://byteofdev.com/
- **malisper.me (Michael Malis)** `[solo]` — the pgrust series: Postgres reimplemented in Rust, with per-optimisation measurements and disclosed benchmark setups (Volcano → batching → operator fusion → SIMD, each timed). Headline multipliers are self-reported; the engineering is first-rate. Surfaced only via live HN Algolia, not via Planet or any newsletter. P2. https://malisper.me/
- **brandur.org/fragments (Brandur Leach)** `[solo]` — short, high-signal Postgres-in-production fragments (pgtestdb template cloning). P3. https://brandur.org/
- **mehmetince.net (Mehmet Ince)** `[solo]` — vulnerability-researcher blog running a six-part "Systemic Risks in the Managed PostgreSQL Industry" series (part 1: a PostGIS memory-corruption chain to privilege escalation at Neon/Supabase/Xata). Rare first-hand Postgres-ecosystem security content; treat forward-looking 0-day claims as unverified until published. P3. https://mehmetince.net/
- **ardentperf.com (Jeremy Schneider)** `[solo]` — Postgres-on-Kubernetes and storage/memory measurement work with reproduction repos; this week's cgroup-v2 `container_memory_working_set_bytes` piece is the best explanation of why that metric misleads for Postgres. P2. https://ardentperf.com
- **planetscale.com/blog (Engineering)** `[org]` — vendor (Postgres + Vitess host) but the engineering posts are substantive Postgres internals: Jan Nidzwetzki's MVCC/bloat deep-dive with runnable psql, planner-goes-rogue postmortems, sharding write-ups. Filter the product/Traffic-Control posts; keep the internals ones. Atom feed at planetscale.com/blog/feed.atom. P3. https://planetscale.com/blog
- **coroot.com/blog** `[org]` — infra-observability vendor; Postgres posts reproduce failure modes (e.g. "Let's Break Autovacuum") rather than listing metrics. P3. https://coroot.com/blog/
- **tapoueh.org (Dimitri Fontaine)** `[solo]` — infrequent but long-form, with every claim verified against a real build; the "Getting Ready for PostgreSQL 19" survey independently reproduced four of the five design problems behind the MERGE/SPLIT PARTITION revert. P2. https://tapoueh.org/blog/
- **richyen.com (Richard Yen)** `[solo]` — catalog archaeology and version-portability tooling (pg-catalog-almanac: a `pg_catalog` diff across 9.6→19); original datasets, no product attached. P3. https://richyen.com/

## PostgreSQL development (primary, highest trust)

- **pgsql-hackers mailing list** `[pipe]` — where features are actually designed and argued. Highest signal for "what's coming". P1. https://www.postgresql.org/list/pgsql-hackers/
- **PostgreSQL commitfest** `[pipe]` — patches under review; a roadmap of near-term features. P2. https://commitfest.postgresql.org/
- **PostgreSQL git commits** `[pipe]` — ground truth for "did X actually land". Use to fact-check claims. P2. https://git.postgresql.org/gitweb/?p=postgresql.git
- **pghackers.com** `[pipe]` — AI-assisted search/explorer over the pgsql-hackers archive; trial as a faster way to triage in-window threads than the raw monthly index. P3. https://www.pghackers.com/

## Wider DBMS & distributed data

- **Andy Pavlo / CMU DB Group blog** `[solo]` — industry analysis, annual "Databases in <year>" retrospective, seminar series. **Demoted P1→P3 2026-09-21:** newest post is 2026-01-04 ("Databases in 2025"), and db.cs.cmu.edu's newest news item is 2026-05-15 — this is effectively an annual publication, not a weekly one. P3. https://www.cs.cmu.edu/~pavlo/blog/ and https://db.cs.cmu.edu/
- **clickhouse.com/blog** `[org]` — Gülçin Yıldırım Jelínek and Sai Srirampur publish real Postgres-adjacent engineering here (physical-WAL-to-ClickHouse replication with architecture + benchmarks). Heavy product mix; filtered watch. Added 2026-09-21. P3. https://clickhouse.com/blog
- **DBMS Musings (Daniel Abadi)** `[dormant]` `[solo]` — isolation/consistency, distributed DB theory made readable. Confirmed 2026-09-14: newest post is **2021-03-25**, five years silent. Dropped from the weekly scan; kept here so it is not re-added. P3. http://dbmsmusings.blogspot.com/
- **Murat Demirbas — Metadata blog** `[solo]` — distributed systems & database papers, paper reviews. **Correction 2026-10-12:** the substack (feed `/feed`) carries teasers only; full text is still published at muratbuffalo.blogspot.com — scan the substack feed, read and link the blogspot post. P2. https://muratbuffalo.blogspot.com/
- **The New Stack — Databases** `[org]` — news/trends; mixed, filter for substance. P3. https://thenewstack.io/data/
- **QuestDB blog** `[org]` — time-series engine internals and skeptical benchmarking-methodology writing; surfaced via a strong HN thread ("Lies, Damn Lies and Database Benchmarks"). P3. https://questdb.com/blog/
- **awesome-database-learning** `[pipe]` — curated internals reading list; mine for new primary sources. P3. https://github.com/pingcap/awesome-database-learning
- **blog.dave.tf (David Anderson)** `[solo]` — occasional but deep systems/columnar-format write-ups (FastLanes Unified Transport Layout). P3. https://blog.dave.tf/
- **cedardb.com/blog (Umbra/TUM lineage)** `[org]` — storage encodings, compression, vectorised execution; no sales pitch. Discovered via Lobsters /t/databases + r/databasedevelopment. P3. https://cedardb.com/blog/
- **elastic.co/search-labs/blog** `[org]` — Elastic's engineering blog; the storage/columnar posts are real engine content (Columnar Mode in 9.5), the rest is product. Worth a monthly skim for the Wider-DBMS section. P3. https://www.elastic.co/search-labs/blog

## Commercial engines (new techniques & inventions — filter marketing hard)

- **SQL Server — Microsoft engineering blogs & docs** `[org]` — "What's new" + engine internals; mine for real optimizer/storage/columnstore/Hekaton-style techniques, not feature sheets. P2. https://techcommunity.microsoft.com/category/sql-server/blog/sqlserver
- **Bob Ward / SQL Server team deep-dives** `[solo]` — internals talks and write-ups. P3. https://learn.microsoft.com/en-us/sql/
- **Oracle Optimizer blog** `[org]` — CBO internals and new optimizer features straight from the team. Checked 2026-09-14 and again 2026-10-12: newest post still **2026-05-06**, five months quiet — the team has essentially stopped publishing. Still worth a monthly look because the content is first-party when it comes; demoted P2→P3. https://blogs.oracle.com/optimizer/
- **Oracle Database Insider / Maria Colgan** `[org]` — In-Memory, new-version internals. P3. https://blogs.oracle.com/database/
- **Franck Pachot** `[solo]` — cross-engine internals (Oracle, Postgres, YugabyteDB, MongoDB); excellent technique-level comparisons. P2. https://dev.to/franckpachot
- **MySQL Server Blog / engineering** `[org]` — `[dormant]` — confirmed 2026-09-07: last post 2025-03-06, and the page now redirects readers elsewhere. Use **blogs.oracle.com/mysql** `[org]` (RSS https://blogs.oracle.com/mysql/rss) instead. P3. https://dev.mysql.com/blog-archive/
- **Percona blog (MySQL/Postgres/Mongo)** `[org]` — often substantive engineering; filter the product posts. P3. https://www.percona.com/blog/
- **MariaDB Foundation blog** `[org]` — engine-level write-ups (e.g. the DuckDB storage-engine line of work); also a clean MariaDB release radar. P3. https://mariadb.org/blog/
- **modern-sql.com (Markus Winand)** `[solo]` — cross-engine SQL-standard conformance and feature comparisons. Site is alive (the feature-support matrix was current to 2026-09-01) but `/blog` **404s** and no blog index or feed URL has been located — so the outlet cannot currently be window-filtered. **Open: find the real index/feed URL.** P2. https://modern-sql.com/
- **shopify.engineering** `[org]` — applied MySQL/InnoDB engineering at scale (SKIP LOCKED reservation pools, composite-PK lock counts, connection-hold-time attribution). Worth a monthly skim for the Commercial-engines section. Index is at the site root — `/blog` 404s (corrected 2026-09-14). P3. https://shopify.engineering/

## Migration experience (real-world reports — prioritise)

- **AWS Database Blog — migrations** `[org]` — Oracle/SQL Server → Postgres/Aurora war stories; technical, watch for product push. P2. https://aws.amazon.com/blogs/database/
- **Stormatics** `[org]` — incident/migration field reports. **Access correction 2026-09-21:** the `/our-blogs` index is a dead archive (newest entry July 2024); real posts live at `stormatics.tech/blogs/<slug>` and a plain fetch of an article returns an empty body — render it in a browser. P2. https://stormatics.tech/
- **fljd.in (Florent Jardin, Dalibo)** `[solo]` — Oracle→Postgres migration mechanics from one of the three authors of PostgreSQL Migrator; writes in FR with an `/en/` mirror. Added 2026-09-21. P3. https://fljd.in/en/
- **pgEdge / Crunchy / EDB migration write-ups** `[no-ledger]` — judge per-post for real lessons vs. pitch; not one outlet — key ledger rows by the post's actual domain instead (pgedge.com, crunchydata.com, enterprisedb.com; the latter two already classed above). P3.
- _Also surface migration posts that appear via Planet PostgreSQL and DB Weekly — they show up there regularly._

## Research venues (cutting edge — check for new proceedings / preprints)

- **VLDB** `[pipe]` — proceedings (PVLDB). P2. https://www.vldb.org/pvldb/
- **SIGMOD / ACM SIGMOD Record** `[pipe]` — major systems papers. P2. https://sigmod.org/
- **CIDR** `[pipe]` — innovative/early systems ideas (e.g. Umbra). P2. https://www.cidrdb.org/
- **DBWorld (SIGMOD)** `[pipe]` — CfPs and community announcements; useful to spot what's hot. P3. https://dbworld.sigmod.org/browse.html
- **arXiv cs.DB** `[pipe]` — database preprints. P2. https://arxiv.org/list/cs.DB/recent

## Conferences & CFP trackers (for the Call-for-papers section)

Find conferences / PGDays / meetups with an **open** CFP, plus applied/research venues close to
Postgres. List a CFP only while its deadline is in the future.

**PostgreSQL community events**
- **PostgreSQL.org — Upcoming events** `[pipe]` — official community event list. P1. https://www.postgresql.org/about/events/
- **PostgreSQL.org — News archive** `[pipe]` — "CFP is now open" announcements land here. P1. https://www.postgresql.org/about/newsarchive/
- **dev.events — Postgres** `[pipe]` — aggregator of Postgres conferences with dates/CFPs. P2. https://dev.events/postgres
- **PGConf.dev** `[pipe]` — the developers' conference. P2. https://www.pgconf.dev/
- **PGConf.EU** `[pipe]` — European community conference (year-versioned site). P2. https://www.pgconf.eu/
- _Regional PGDays_: Nordic PGDay, PGDay Paris, PGDay Boston, PGDay UK / Lowlands, PGDay Israel, FOSDEM PGDay, Prague PostgreSQL Developer Day (p2d2.cz), Swiss PGDay, PGConf NYC / India. P3.

**Applied & research DB-systems venues (close to Postgres)**
- **VLDB** `[pipe]` — rolling monthly PVLDB research deadlines. P2. https://www.vldb.org/
- **ACM SIGMOD** `[pipe]` — multi-round research deadlines (year-versioned site). P2. https://sigmod.org/
- **CIDR** `[pipe]` — innovative/early systems ideas. P2. https://www.cidrdb.org/
- **IEEE ICDE** `[pipe]` — https://icde.org/ . P3.
- **DEBS** `[pipe]` — distributed & event-based systems. https://debs.org/ . P3.
- **USENIX ATC / OSDI** `[pipe]` — systems venues with frequent DB work. https://www.usenix.org/conferences . P3.
- **WikiCFP — databases** `[pipe]` — academic CFP aggregator. http://www.wikicfp.com/cfp/call?conference=databases . P3.
- _Practitioner_: P99 CONF, HYTRADBOI. P3.

## Non-English sources (multilingual)

_Scan these in their native language and present items per the non-English formatting rule
(English headline + one-liner, a language tag, original title in parentheses). The same
anti-marketing and fact-check bar applies — verify technical claims against the original, not
just a translation._

_Prefer each source's RSS/Atom feed where available (dated, language-native, fetches cleanly).
For JS-heavy or region-specific sites that return stale/empty HTML — Chinese aggregators
(modb.pro), PolarDB / Alibaba Cloud, PingCAP, also Reddit and Qiita — render them with the
Claude-in-Chrome browser tools instead of a plain fetch. Treat web search as English/US-biased:
use it to confirm, not to discover._

### Russian `[ru]`
- **Postgres Pro blog** `[org]` — Russian Postgres vendor; internals, patches, version deep-dives (some cross-posted in EN). P2. https://postgrespro.ru/blog
- **Habr — PostgreSQL hub** `[pipe]` — large RU dev community; internals posts and production war stories. `[js]` P2. https://habr.com/ru/hubs/postgresql/
- **Greengage blog** `[org]` — Greenplum-lineage Postgres MPP; ops/internals (pg_upgrade/ggupgrade, ggrebalance). Watch for MPP-on-Postgres internals. P3. https://habr.com/ru/companies/greengage/articles/

### Chinese `[zh]`
- **PingCAP / TiDB blog (CN)** `[org]` — distributed SQL internals, Raft, TiKV. **2026-10-26: cn.pingcap.com/blog now redirects to the homepage** — use the TiDB community blog (tidb.net / pingkai.cn) instead. P3. https://cn.pingcap.com/blog/
- **tidb.net (TiDB 社区)** `[pipe]` — the TiDB user-community blog (redirects to pingkai.cn). Heavily padded with certification diaries and 架构选型 solution pages, but the tuning post-mortems and index deep-dives are real and dated. Currently the most reliably *readable* Chinese DB source — mine it, don't subscribe. **Access correction 2026-09-21: browser only** — plain fetch of `pingkai.cn/tidbcommunity/blog` returns an empty body. Authors worth following: **拍脑袋小助手**, **TiDBer_wangwenjing** (both `[solo]`, reproducible lab write-ups with version/topology/SQL); the "TiDB官方" account is pure PR. P3. https://tidb.net/blog
- **OceanBase** `[org]` — distributed DB engineering write-ups (CN). Use the community blog https://open.oceanbase.com/blog (最新 sort; browser only, renders after a few seconds). 2026-10-05: in-window output was all AgentBase product posts. P3. https://open.oceanbase.com/blog
- **Alibaba Cloud developer (PolarDB / AnalyticDB)** `[pipe]` — engine internals; huge, filter hard. `[js]` P3. https://developer.aliyun.com/
- **modb.pro (墨天轮)** `[pipe]` — Chinese DBA community and articles. Retired 2026-09-14 (no enumerable listing); **reinstated 2026-10-26**: from a modb.pro tab, same-origin `fetch('/api/knowledges/find/v2?pageNum=N&pageSize=50&type=1')` returns a dated article list (`type=3` = news) and `/db/<id>` pages are server-rendered. ~300 articles/week, mostly vendor PR and AI filler — mine for source-level analyses (e.g. 移动云HaishanDB, `modb.pro/u/400851` `[org]`). P3. https://www.modb.pro/
- **老冯云数 / blog.vonng.com (Ruohang Feng, Pigsty)** `[solo]` — high-signal PG-ecosystem essays, several per week; EN mirrors at /en/. Watch for Pigsty self-promo, the engineering is real. P2. https://blog.vonng.com/

### French `[fr]`
- **Dalibo blog** `[org]` — French Postgres consultancy; substantive internals (FR, some EN). P2. https://blog.dalibo.com/ · RSS https://blog.dalibo.com/feed.xml
- **dbi-services blog** `[org]` — Swiss; PG/Oracle/SQL Server ops (FR + EN). P3. https://www.dbi-services.com/blog/

### German `[de]`
- **Cybertec (DE)** `[org]` — `[dormant]` — confirmed gone 2026-09-07: `/de/` returns 200 but redirects to `/en/`, and both `/de/postgresql-blog-de/` and `/de/category/blog-de/` 404. No German-language Cybertec blog exists any more; use the EN edition. Do not re-add. https://www.cybertec-postgresql.com/de/
- **heise online — Datenbanken / PostgreSQL topic pages** `[org]` — **the `[de]` gap is closed (2026-09-14).** Edited German IT press with a live database beat: server-rendered, dated via `<time datetime>`, enumerable with a plain fetch. Mix of product news (drop it) and genuine `hintergrund` features (keep) — some behind the heise+ paywall. P2. https://www.heise.de/thema/Datenbanken · https://www.heise.de/thema/PostgreSQL
- _Also checked and rejected for `[de]`: **credativ.de/blog** redirects to `/en/blog/` (German edition retired, same failure mode as Cybertec DE) and the English blog is itself stale, newest post 2026-07-17; **dbi-services** publishes in English despite the Swiss base._

### Japanese `[ja]`
- **Qiita — PostgreSQL tag** `[pipe]` — large JP dev community; how-tos and internals. `[js]` P3. https://qiita.com/tags/postgresql · RSS https://qiita.com/tags/postgresql/feed
- **SRA OSS (JP) — «pgsql-hackersウォッチ»** `[org]` — a monthly pgsql-hackers digest written by a Postgres contributor (Yugo Nagata); the single most useful non-English source for tracking upstream discussion, and it lands in the first week of each month. The rest of the site is minor-version release notes. **URL corrected 2026-09-14**: `/tech-blog/postgresql-development-trends/` 404s; the posts live under the **PostgreSQL開発動向** category on the tech-blog index. Cadence confirmed — it lands ~4th–7th of the month, so it normally falls in the *first* week’s digest. P2. https://www.sraoss.co.jp/tech-blog/
- **Publickey (Junichi Niino)** `[solo]` — Japanese DBMS/cloud journalism; server-rendered, fetches reliably. P3. https://www.publickey1.jp/
- **gihyo.jp «OSSデータベース取り時報»** `[org]` — monthly MySQL/PG/Tsurugi column, lands ~1st of each month. P3. https://gihyo.jp/

_Discover more per the self-update rule — pin precise regional blogs/authors/channels
(incl. Telegram, WeChat, Qiita) as you find keepers; retire dead ones._

## New sources added (log)

_Pending — class decides which quarterly-review threshold applies (solo vs. org), so these
wait on the owner rather than being guessed. Once classed, promote to the section above and
remove the line here._
- hexacluster.ai/blog (Avi Vallarapu) — benchmark-backed Postgres tuning write-ups (HammerDB TPROC-C on HOT updates / fillfactor); numbers, not checklists. Appears on Planet PostgreSQL. P3. https://hexacluster.ai/blog
- seedfa.st/blog (Mikhail Shytsko) — short, reproduced-against-a-real-version Postgres failure-mode posts (sequence-out-of-sync after a fixture load on 18.6; the USERSET `statement_timeout` kill-switch escape, with the cancel timed at 2.060s). Appears on Planet PostgreSQL. Second published item in a month. P3. https://seedfa.st/blog
- acadia.engineering/blog (Evan Czaplicki) — Datalog-inspired relational query-language project; two substantive posts in consecutive weeks ("Rethinking Database Programming," "Solving the 1+N Query Problem"), each driving genuine cross-platform HN/Reddit debate. **2026-09-21: could not be reached this run — the URL needs re-confirming before the next sweep. Note it is NOT `acadia.io`, which is an unrelated retail-media marketing agency.** P3. https://acadia.engineering/blog

_Added 2026-09-14, classed on entry:_
- **valkey.io/blog** `[org]` — the Valkey project’s own blog; the "Technical Deep Dive" category is actually technical (cluster-wide big-key discovery without offline RDB parsing) and it publishes roughly weekly. Fills a Redis-lineage gap the list had entirely open. P3. https://valkey.io/blog/
- **vyruss.org (Jimmy Angelakos)** `[solo]` — Postgres backup internals from someone rebuilding the tooling in Go after pgBackRest lost corporate backing and the maintainer archived the repo in April 2026. Low volume; worth a standing watch as that story develops. P3. https://vyruss.org/blog/
- **tigerdata.com/blog** `[org]` — the ex-Timescale blog, publishing plain Postgres-internals material again under the Tiger Data name (WAL write amplification measured with `pg_stat_wal`, table bloat). **Caveat:** several posts carry an agency byline ("NanoHertz Communications") rather than a named engineer, and the tail of each is a funnel — check the method every time, and cite the post’s own measured numbers rather than its conclusion. P3. https://www.tigerdata.com/blog
- **blog.pgxn.org (David E. Wheeler)** `[solo]` — PGXN development log; low volume, high signal on extension *distribution* infrastructure (doc/image link resolution, reindexing). Where Wheeler’s output moved after justatheory.com went quiet. P3. https://blog.pgxn.org/
- **heise.de Datenbanken / PostgreSQL** `[org]` — see the German section above; promoted straight in rather than parked here, because it closes a gap that had been open for weeks.

_Added 2026-09-21, classed on entry (all promoted straight into the sections above):_ commandprompt.com/blog `[solo]`, snowflake.com engineering `[org]`, markwkm.blogspot.com `[solo]`, vondra.me `[solo]`, clickhouse.com/blog `[org]`, hdombrovskaya.wordpress.com `[solo]`, fljd.in `[solo]`.
- **babel.postgresql.org** `[pipe]` — not a news source: the PostgreSQL NLS translation-status dashboard. Standing reference for translation/community items (it is the primary artefact behind the zh_CN catalog story of 2026-09-14). P3. https://babel.postgresql.org/

_Added 2026-09-28, classed on entry:_
- **pgstef.github.io (Stefan Fercot)** `[solo]` — pgBackRest failure modes reproduced end to end on real multi-node setups (archive_mode on a promoted standby). Appears on Planet. P3. https://pgstef.github.io/
- **now-next.nl/en/insights (Chris van Eijk)** `[solo]` — measured multi-tenant Postgres series (indexes, gapless per-tenant numbering, RLS, partitioning) benchmarked on PG17; several posts per week — publish only the measured ones, the index/overview posts are thin. P3. https://now-next.nl/en/insights/
- **emptysqua.re (A. Jesse Jiryu Davis)** `[solo]` — DB-research paper reviews and TLA+ writing; pairs with Murat Demirbas. P3. https://emptysqua.re/blog/
- **dbos.dev/blog** `[org]` — Postgres postmortems from a durable-execution engine built on it (SELECT DISTINCT scaling, MVCC delete locality); product mix, judge per post. P3. https://www.dbos.dev/blog
- **SOFTPOINT on Habr («Записки оптимизатора 1С»)** `[org]` — 20+ parts of measured 1C-on-PostgreSQL work (Huge Pages, memory, parallelism) with perf counters; last section of each post plugs their monitoring product. Reached via the Habr hub, so ledger rows key to the hub. P3. https://habr.com/ru/companies/softpoint/articles/
- _Access notes (2026-09-28):_ **Murat Demirbas** now publishes at **muratdemirbas.substack.com** (the 2026-09-23 review was found there, not on muratbuffalo.blogspot.com) — confirm and move the entry's URL next run. **tapoueh.org/blog/** index 404s (GitHub Pages); posts live at `/blog/YYYY/MM/<slug>/` and are on Planet. vondra.me and tapoueh.org article bodies come back empty to plain fetch — take text from Planet's page or the real browser.

_Added 2026-10-05, classed on entry:_
- **thegresqlpost.org (Vik Fearing)** `[solo]` — SQL-standard and relational-theory essays from a standard-committee member, with real Postgres history (hints, `OFFSET 0`, pg_plan_advice). About one essay a month. Feed https://thegresqlpost.org/rss.xml. P2. https://thegresqlpost.org/
- **deferworks.org** `[solo]` — query optimisation from the papers (six-part join-ordering series: DPccp → DPhyp → CD-E), with Rust code; author is a tpchgen-rs maintainer. Feed https://deferworks.org/rss.xml. P3. https://deferworks.org/
- **paradedb.com/blog** `[org]` — search-in-Postgres internals (postings layout in Postgres pages, MAXSCORE); vendor, judge per post. No feed found yet. P3. https://www.paradedb.com/blog
- **lwn.net** `[org]` — edited coverage of Postgres–kernel work and community process; paywalled for a week, subscriber links surface on HN. No DB-only feed. P3. https://lwn.net/
- **duckdb.org** `[org]` — engine-team posts; release posts carry full fix lists. Feed https://duckdb.org/feed.xml. P2. https://duckdb.org/news/
- **qiita.com/asahide** `[solo]` [ja] — measured AWS-database write-ups (version, ACU, data size stated). Feed https://qiita.com/asahide/feed `[unverified feed URL]`. P3. https://qiita.com/asahide
- _Classes resolved for ledger outlets seen this run (not promoted to the scan list):_ trigger.dev `[org]`, turbopuffer.com `[org]`, turso.tech `[org]`, supabase.com `[org]`, embracethered.com `[solo]`, bolna.ai `[org]`, cortexridge.com `[org]`, people.planetpostgresql.org/devrim `[solo]`, neon.com `[org]`, databricks.com `[org]`, oliverdb.ai `[org]`, weavori.com `[org]`, infoq.com `[org]`, barddoo.com `[solo]`, pgedge.com `[org]`.

_Added 2026-10-12 (week of 2026-10-05), classed on entry:_
- **peter.eisentraut.org (Peter Eisentraut)** `[solo]` — committer's own blog; infrequent, first-hand on project process and SQL features (the PG19 reverts post). On Planet. Feed likely `/atom.xml` — unverified. P2. http://peter.eisentraut.org/
- **kmoppel.github.io (Kaarel Moppel)** `[solo]` — scripted multi-cloud Postgres benchmarks with runners published (~800 h PG18 vs PG19 OLTP run). P3. https://kmoppel.github.io/
- **prateek-arora.github.io (Prateek Arora)** `[solo]` — measurement-first index-advisor / planner experiments with pre-registered criteria; tool-adjacent (PgLens). Has RSS (URL not captured). P3. https://prateek-arora.github.io/
- **igor-suhorukov.github.io (Igor Suhorukov)** `[solo]` — extension-level executor/MPP experiments on PG19 (Cloudberry port, pg_vexec); also posts the same pieces in Russian on Habr — key ledger rows to this site. Code mostly LLM-written; benchmarks single-machine. P3. https://igor-suhorukov.github.io/blog/
- **incident.io/blog** `[org]` — production Postgres engineering (MultiXact/SAVEPOINT queue throttling). Not on Planet; surfaced via HN. P3. https://incident.io/blog
- **stackgres.io/blog** `[org]` — Postgres-on-Kubernetes / Citus vendor; occasional measured architecture posts, filter the product ones. P3. https://stackgres.io/blog/
- **blog.renatocron.com — "Sorted Runs" (Renato Cron)** `[solo]` — LSM/object-storage series (RocksDB, Pebble, S3, SlateDB) that checks claims against code and reports production numbers. Feed https://blog.renatocron.com/rss.xml. P2. https://blog.renatocron.com/
- **tomalard.github.io (Tom Alard)** `[solo]` — independent measured ClickHouse-at-scale write-up (codec vs Parquet bytes/row). No feed. Watch. P3. https://tomalard.github.io/
- **marcobambini.substack.com (Marco Bambini)** `[solo]` — SQLite internals (sqlite-multiwriter VFS); self-reported benchmarks. Feed `/feed`. P3. https://marcobambini.substack.com/
- **tidesdb.com/blog (Alex Gaetano Padula)** `[solo]` — LSM storage-engine posts with disclosed hardware and raw data; one-author vendor blog, cite numbers as self-reported. **URL corrected 2026-11-02:** `/articles/` 404s, the index is `/blog/`. P3. https://tidesdb.com/blog/
- **mongodb.com/company/blog/engineering** `[org]` — MongoDB engineering (Atlas Infinite disaggregated storage series; parts 2–3 promised). Filter product posts. P3. https://www.mongodb.com/company/blog/engineering
- **Zenn — PostgreSQL topic** `[pipe]` [ja] — Japanese dev platform; dated JSON topic API `zenn.dev/api/articles?topicname=postgresql&order=latest&count=48` (browser). Produced the week's best [ja] item. P2. https://zenn.dev/topics/postgresql
- _Authors to watch (zh):_ **士心** on open.oceanbase.com/blog (source-level optimizer write-ups) and **克里克里克** on tidb.net (diagnostic write-ups with logs).
- _Classes resolved for ledger outlets seen this run (not promoted):_ luroconnect.com `[org]`, 6it.dev `[solo]`, blog.janestreet.com `[org]`, cockroachlabs.com `[org]`, getclera.com `[org]`, explainmeasured.com `[solo]` (probation: reproducible but textbook so far), postgres-contrib.org `[org]`, n-the-loop.com `[solo]`, theconsensus.dev `[org]`, pivotlake.io `[org]`, bronto.io `[org]`, pingcap.com `[org]`, sqlite.org `[org]`, jira.mariadb.org `[pipe]`, pgsql-announce `[pipe]`, cidrdb.org `[pipe]`, passdatacommunitysummit.com `[org]`, cybertec-postgresql.com `[org]`, qiita.com/shannonbase `[org]`, zenn.dev/ryoya_cre8tor `[solo]`.
- _Status notes:_ DuckDB 2.0 is now dated 2026-10-21 (release calendar). emptysqua.re, deferworks.org (no part 2 yet), valkey.io and shopify.engineering had nothing in the 10-05 window. French and German sources were dry this week (Dalibo newest 10-02, heise newest 10-01).

_Added 2026-10-19 (week of 2026-10-12), classed on entry:_
- **exobench.ai/blog (Alexander Ioffe)** `[solo]` — resolved from the pending log: one steady author, benchmark write-ups with disclosed builds and plans (the `synchronize_seqscans` EXPLAIN-variance post). Tool-adjacent; headlines lean clickbait, bodies are measured. Planet per-author feed exobench.ai/planet-postgresql.xml (unverified). P3. https://exobench.ai/blog
- **depesz.com (Hubert 'depesz' Lubaczewski)** `[solo]` — long-running Postgres blog; reproducible measurements (hstore vs jsonb audit diffs). Was missing from this list. Feed https://www.depesz.com/feed/ `[unverified]`. P2. https://www.depesz.com/
- **materialize.com/blog** `[org]` — storage-layer engineering on Postgres as a metadata store, with Lean 4 proofs (linearizable log on READ COMMITTED). Mostly product; judge per post. Feed https://materialize.com/rss.xml. P3. https://materialize.com/blog/
- **lakehousebox.com/blog** `[org]` — measured DuckDB/Iceberg benchmarks that report regressions as well as wins. P3. https://lakehousebox.com/blog/
- **cdelmonte.dev (Christian Del Monte)** `[solo]` — source-level DataFusion planner explainers (ordered scans over sorted Parquet). P3. https://cdelmonte.dev/
- **lemire.me (Daniel Lemire)** `[solo]` — compressed bitmaps, SIMD, parsing; Roaring author (Redis 8.12 roaring bitmaps). Feed https://lemire.me/blog/feed/. P3. https://lemire.me/blog/
- _Classes resolved for ledger outlets seen this run (not promoted):_ surrealdb.com `[org]`, yugabyte.com `[org]` (feed /blog/feed/), blog.cloudflare.com `[org]`, devblogs.microsoft.com/powerplatform `[org]`, plutus-cloud.com `[org]`, brentozar.com `[solo]`, enterprisedb.com `[org]`, zenn.dev/acntechjp `[org]`, qiita.com/skillogy `[org]` (tentative — may be a training company), zenn.dev/toge510 `[solo]`, qiita.com/aichance `[solo]`, qiita.com/sin9_ha `[solo]`, event-driven.io `[solo]`, dbadevops.com `[solo]`, drunkdba.medium.com `[solo]`, blog.hubfly.space `[org]`, theregister.com `[org]`, i-programmer.info `[org]`, infoq.com `[org]`, talkingpostgres.com `[org]`, infino.ai `[org]`, oursqlfoundation.org `[org]`, techcommunity.microsoft.com/sqlserver `[org]`, aws.amazon.com/blogs/big-data `[org]`, blogs.oracle.com/sql `[org]`, neon.com `[org]`, pganalyze.com `[org]`, pgday.com.mx `[org]`, pgconf.asia `[org]`.
- _Status notes:_ Planet's front page and RSS hold only the newest 30 posts, which reached back only to Tuesday this week — Monday needed a short-link walk. No fr/de items in window (Dalibo newest 10-02, LinuxFr postgresql tag 09-16). cockroachlabs `/rss.xml` and mongodb `/blog/rss` are stale (newest Aug/Jun) — read their HTML indexes. developer.aliyun.com PolarDB-PG group is stale (~7 months). Unopened lead: blog.wegenz.in (RocksDB page-cache reclaim vs direct-I/O stalls, cited by Percona).

_Added 2026-10-26 (week of 2026-10-19), classed on entry:_
- **dbmsdrops.kindahl.net — "Database Drops" (Mats Kindahl)** `[solo]` — step-by-step series building a DSM-backed table access method (`pg_memtable`), down to call order inside `RelationSetNewRelfilenumber`. On Planet but its posts fell off the front page; WordPress feed `/feed/` likely `[unverified]`. P2. https://dbmsdrops.kindahl.net/
- **brooker.co.za (Marc Brooker)** `[solo]` — metastability and distributed-database internals from first-hand systems work. Feed https://brooker.co.za/blog/rss.xml (confirmed). P2. https://brooker.co.za/blog/
- **jepsen.io (Kyle Kingsbury)** `[solo]` — primary-source correctness analyses. `/analyses.rss` returned no items; check the analyses index. P2. https://jepsen.io/analyses
- **Planet MySQL** `[pipe]` — MySQL-ecosystem aggregator (Oracle, Percona, VillageSQL, Continuent); the commercial-engines side had no aggregator. Feed `/rss20.xml` `[unverified]`. P2. https://planet.mysql.com/
- **datafusion.apache.org/blog** `[org]` — engine-level measurement posts by contributors (point lookups in Parquet). Feed https://datafusion.apache.org/blog/feed.xml (confirmed). P3. https://datafusion.apache.org/blog/
- **awide.tech/blog (Awide Labs)** `[org]` — source-level deep-dives on a PG17 PolarDB-for-PostgreSQL fork (CSN snapshots, PolarFS leases, LSN in ReadyForQuery, transaction splitting at the proxy); watch for product push. Feed https://awide.tech/rss.xml (advertised via `<link rel=alternate>`, 2026-11-02). P3. https://awide.tech/blog
- **philipotoole.com (Philip O'Toole)** `[solo]` — rqlite author; distributed-SQLite history and design. Feed https://philipotoole.com/feed/ (confirmed). P3. https://philipotoole.com/
- **villagesql.com/blog** `[org]` — MySQL-fork engineering plus a fortnightly MySQL roundup. No feed found. P3. https://villagesql.com/blog/
- **habr.com/ru/companies/ppr (Программный Продукт)** `[org]` [ru] — measured TOAST internals with source references; covered by the Habr hub. P3. https://habr.com/ru/companies/ppr/articles/
- **zenn.dev/tokium_dev** `[org]` [ja] — measured PG 18 schema series (hierarchy storage, part 3 due); read via the Zenn topic API. P3. https://zenn.dev/tokium_dev
- **Alibaba 数据库内核月报** `[org]` [zh] — alive again (2026/09 issue posted 2026-10-09); pages carry no dates, use the HTTP `Last-Modified` header. No feed. P3. http://mysql.taobao.org/monthly/
- _Classes resolved for ledger outlets seen this run (not promoted):_ starburst.io `[org]`, documentdb.io `[org]`, techcommunity.microsoft.com/adforpostgresql `[org]`, github.com/clickhouse/clickbench `[org]`, medium.com/@yanivleven `[solo]`, mydbanotebook.org `[solo]`, karenjex.blogspot.com `[solo]`, gabrielebartolini.it `[solo]`, data-bene.io `[org]`, postgrespro.com `[org]`, postgis.net `[org]`, pgsql-tweaks.org `[solo]`, reeve.page `[org]`, alekseialeinikov.com `[solo]`, lab4.app `[org]`, postgresql.fastware.com `[org]`, mariadb.org `[org]`, github.com/podomy `[org]`, github.com/fatlotus `[solo]`, github.com/kividbio `[org]`, habr.com/ru/users/zhogov1985 `[solo]`, habr.com/ru/companies/yoomoney `[org]`, habr.com/ru/companies/sberbank `[org]`, open.oceanbase.com/blog `[org]`, infoq.cn `[org]`, modb.pro/u/* (individual accounts `[solo]`; 400851, 668610, 669601 `[org]`), zenn.dev/jtcc and zenn.dev/everrise_blog `[org]`, qiita.com/inflab_official `[org]`, other qiita/zenn user accounts `[solo]`.
- _Status notes:_ quiet P1/P2 outlets this week — commandprompt.com (newest 09-17; the weekly REL_19 commit ledger stopped five weeks ago), Bruce Momjian (09-21), vondra.me (10-01), thegresqlpost.org (rss.xml parsed empty), smalldatum (06-19), Oracle Optimizer (05-06), transactional.blog (2025-10), notes.eatonphil.com (Phil Eaton now writes at theconsensus.dev, articles paywalled two weeks), TigerBeetle (09-17), rocksdb.org (08-24). openGauss blog dormant (newest 08-13); Tencent Cloud developer search is AI spam; InfoQ China's DB channel is mostly translations. Feeds: `igor-suhorukov.github.io/feed.xml` and `peter.eisentraut.org/atom.xml` 404 (neither is in feeds.opml); `blog.pgxn.org/rss` returns 0 items; `event-driven.io/rss.xml` items carry no dates. Planet's front page reached back only to Tuesday again — six in-window posts were found only by walking hidden short IDs.

_Added 2026-11-02 (week of 2026-10-26), classed on entry:_
- **databasearchitects.blogspot.com — "Database Architects" (Thomas Neumann, Viktor Leis, Peter Boncz, Altan Birler; TUM/CWI)** `[org]` — low volume (three posts in 2026) but primary-source optimizer and benchmark thinking from the Umbra group; "The Benchmarking Crisis" hosted the pgrust author's reply in its comments. Feed https://databasearchitects.blogspot.com/feeds/posts/default (confirmed). P2. https://databasearchitects.blogspot.com/
- **rhaas.dev (Robert Haas)** `[solo]` — the committer's own blog (moved from rhaas.blogspot.com in Dec 2026; old posts remain there): essays and the yearly contribution statistics, now a nightly public dataset. Feed https://rhaas.dev/rss.xml (confirmed). P2. https://rhaas.dev/
- **photoroom.com/inside-photoroom** `[org]` — engineering blog with first-hand Postgres production incidents and numbers (31.7 TB of slot-retained WAL; an anti-wraparound autovacuum blocking an FK add). Not on Planet; surfaced via Postgres Weekly. Feed URL not checked. P3. https://www.photoroom.com/inside-photoroom
- **manishrjain.com (Manish R Jain)** `[solo]` — Dgraph/Badger author; Egres (Zig, Postgres-compatible, LSM forest, bitmap-index intersection) with a published methodology page. Self-reported numbers. P3. https://manishrjain.com/
- **postgis.net/news** `[org]` — release radar with full change lists (3.7.0: PG 14–19, tiger/address_standardizer split out, leakproof btree support functions). Feed https://postgis.net/news/feed.xml (confirmed). P3. https://postgis.net/news/
- **shiftmag.dev (Infobip ShiftMag)** `[org]` — engineering magazine; a real Debezium + Patroni permanent-slots failover analysis (2026-08-28) surfaced on HN this week, out of window. Watch. P3. https://shiftmag.dev/
- **zenn.dev/safie_inc (Safie)** `[org]` [ja] — measured ops post-mortems (the RDS Proxy cutover outage, reproduced with Locust). Read via the Zenn topic API. P3. https://zenn.dev/p/safie_inc
- **qiita.com/radarworks (KoedoDB)** `[solo]` [ja] — runs a per-tenant-microVM Postgres service and publishes benchmark scripts (runc/gVisor/Kata/Cloud Hypervisor with pgbench on 18.6). P3. https://qiita.com/radarworks
- _Authors to watch (zh), alongside 士心 and 克里克里克:_ **五月 (张瑞远)** on open.oceanbase.com/blog (uid 627887360; production-ticket write-ups with official root causes and minimal repros); **DarkAthena** (`modb.pro/u/445229` `[solo]`, openGauss/GaussDB internals debugging); **河马coding** on modb.pro (measured PG 19 posts, but WeChat-synced with no `/u/` page — no stable outlet key, ledger rows key to `modb.pro`). _(ru):_ **ialeroev** (`habr.com/ru/users/ialeroev` `[solo]`) — one post so far; the postgresql-leapfrog repo is the thing to watch.
- _Classes resolved for ledger outlets seen this run (not promoted):_ prisma.io `[org]`, pinecone.io `[org]`, unitautogen.com `[org]`, cortexridge.com `[org]`, dennisforbes.ca `[solo]`, victoriametrics.com `[org]`, arrow.apache.org `[org]`, ronaldbradford.com `[solo]`, rhaas.blogspot.com `[solo]`, habr.com/ru/companies/ruvds `[org]`, habr.com/ru/users/* `[solo]` (ialeroev, shroud_tdm, gandjustas, Vurtatoo, BarredEwe, alander1984, akamalov781, LittleDeveloper-CSharp), habr.com/ru/users/iLocks `[org]`, modb.pro/u/4239, /445229, /395885, /489380, /667980, /374843, /461941 `[solo]`, modb.pro/u/471017 `[org]`, zenn.dev/winebarrel, zenn.dev/warrobotsxyz, zenn.dev/joemike, zenn.dev/techdbblog, zenn.dev/sponge841841, qiita.com/shusaku009, qiita.com/hsmto25519, qiita.com/yuuzin217, qiita.com/techdbblog `[solo]`, zenn.dev/kamuidash_tech `[org]`, sraoss.co.jp `[org]`, heise.de `[org]`.
- _Status notes:_ quiet P1/P2 outlets this week — commandprompt.com (newest 09-17; the weekly REL_19 commit ledger has been stopped six weeks), Bruce Momjian (09-21), vondra.me (10-01), tapoueh.org (10-13), depesz (10-16), pganalyze (10-15, product), crunchydata (09-02), thegresqlpost.org (09-29), brooker.co.za (10-23), datafusion (10-24), deferworks.org (Join Ordering Part 2 on 10-25, one day before the window), cedardb (10-23), Oracle Optimizer (05-06), smalldatum (06-19), fljd.in (09-16), shopify.engineering (10-22, no DB post since September). blogs.oracle.com/database produced ~17 Oracle AI World product posts in one week — scan its feed for the rare technical item only. mongodb.com/company/blog/engineering **404s** (posts live at `/company/blog/technical/<slug>`, no enumerable index) — HN only. Planet's front page reached back to Friday this week, so no short-link walk was needed. postgrespro.ru/blog carries no dates and is corporate PR — scan Habr instead. Carry-overs for next week: Alibaba 数据库内核月报 2026/10 (two DuckDB executor articles; `Last-Modified` Nov 2), SRA OSS's October pgsql-hackersウォッチ (due ~Nov 4–7), the Nov 2 arXiv listings.

_Added 2026-11-09 (week of 2026-11-02), classed on entry:_
- **jfg-mysql.blogspot.com (Jean-François Gagné)** `[solo]` — long-running MySQL replication/InnoDB blog; checks vendor benchmark framing against the numbers (the MariaDB "3× faster" vs the pre-regression baseline). Arrives via Planet MySQL. Feed https://jfg-mysql.blogspot.com/feeds/posts/default (not byte-verified). P3. https://jfg-mysql.blogspot.com/
- **posthog.com/blog** `[org]` — first-hand warehouse-architecture reversals with production numbers (ClickHouse → DuckDB/DuckLake → Trino/HogLake, ~2 PB). Found via HN and Lobsters. Feed not checked. P3. https://posthog.com/blog
- **devblogs.microsoft.com/azure-sql** `[org]` — "Under the Hood: The Research Behind Microsoft SQL" series (recaps of the papers behind SQL Server features, with a "what changed since the paper" section). Recaps, not primary work — judge per post. Feed https://devblogs.microsoft.com/azure-sql/feed/ (browser-confirmed). P3.
- **zenn.dev/forcia_tech (FORCIA Tech Blog)** `[org]` [ja] — reproducible database tuning from production (postgres_fdw: 1,622 s → 1.0 s on a two-cluster repro). Read via the Zenn topic API. P3. https://zenn.dev/p/forcia_tech
- **GreatSQL community (greatsql.cn, syndicated to modb.pro)** `[org]` [zh] — MySQL-fork replication/binlog case studies from production tickets, with experiments. Ledger rows key to modb.pro. P3. https://greatsql.cn/
- _Authors to watch:_ **softwind** (`habr.com/ru/users/softwind` `[solo]`, Oracle PL/SQL wrap/DIANA reverse engineering); **tomozilla** (`qiita.com/tomozilla` `[solo]`, measurement-first Supabase/pooler write-ups with a GitHub lab); **瓶盖吃芥末** on modb.pro (PG storage-corruption repair records; no `/u/` id captured). Low-yield modb.pro author: "这个DBA有点耶" (generic MySQL pieces with factual slips).
- _Classes resolved for ledger outlets seen this run (not promoted):_ garbagecollected.io `[solo]`, stokerpostgresql.blogspot.com `[solo]`, proopensource.it `[solo]`, vibhorkumar.wordpress.com `[solo]`, dataegret.com `[org]`, stormatics.tech `[org]`, erikdarling.com `[solo]` (feed confirmed, now in feeds.opml), github.com/orioledb `[org]`, github.com/duckdb `[org]`, vonng.com `[solo]` (English pages of blog.vonng.com), github.blog `[org]`, materialize.com `[org]`, habr.com/ru/companies/tantor `[org]`, habr.com/ru/companies/otus `[org]`, habr.com/ru/companies/rwb `[org]`, habr.com/ru/companies/domclick `[org]`, habr.com/ru/companies/piter `[org]`, habr.com/ru/users/* `[solo]` (danielspravtsev, softwind, shroud_tdm, marswwu, nvorobev, d_bulashev, opium, verin_is, patientzero, grelikt, saprahan, softcoder2020), zenn.dev/snowflakejp, zenn.dev/container_cms, zenn.dev/wogo_techblog, zenn.dev/ncdc `[org]`, qiita.com/oracle `[org]`, other zenn/qiita user accounts this run `[solo]`.
- _Status notes:_ quiet P1/P2 outlets this week — commandprompt.com (09-17), vondra.me (10-01), peter.eisentraut.org (10-09), rhaas.blogspot.com (10-30), thegresqlpost.org (09-29), ardentperf (10-21), malisper.me (10-29), pgstef (09-23), kmoppel (10-08), brandur (09-17), brooker.co.za (10-23), emptysqua.re (10-24), cedardb (10-23), paradedb (10-27), crunchydata (09-02), cybertec (10-27), jonathanlewis (06-26), Oracle Optimizer (05-06). **smalldatum** newest post 2026-06-20 — nearly five months silent. jepsen.io: no new analysis since ParticleDB (10-31). heise.de had no DB item 10-30..11-08; Dalibo posted only the PGSession 19 programme. Carry-overs for next week: now-next.nl "json vs jsonb" (dated Nov 9 on the page), OceanBase function-index `sql_mode` post (publishTime Nov 9). Missed by the 10-26 issue (now out of window): NexHealth's 4 TB live-Postgres migration (10-21), pgEdge "Burnt TOAST" (10-30).

_Added 2026-11-16 (week of 2026-11-09), classed on entry:_
- **transactional.blog (Alex Miller)** `[solo]` — replication and storage essays and talk transcripts from a FoundationDB-lineage engineer (HPTS'26 "Please implement a quorum database"). Feed https://transactional.blog/feed.xml (confirmed). P2. https://transactional.blog/
- **xminxmax.dev (Bryan Green)** `[solo]` — Postgres internals tooling: ETW trace probes for Windows builds (CF 7566) and pg_scalpel, an interpreter running inside a live backend. Syndicated to Planet but tends to sit hidden behind short links. Feed https://xminxmax.dev/index.xml (confirmed). P2. https://xminxmax.dev/
- **agentml.ai/blog (Jianghua Yang, pg_orca)** `[org]` — source-level posts on running the ORCA optimizer as a PG 18/19 extension, with a regression harness against the stock planner. On Planet. No feed found. P3. https://agentml.ai/blog
- **jordivillar.com (Jordi Villar)** `[solo]` — ClickHouse internals and engineering (serverless ClickHouse on plain_rewritable S3 disks). Found via HN. Feed https://jordivillar.com/rss.xml (confirmed). P3. https://jordivillar.com/
- **SQL Server techcommunity** — feed note: a category RSS exists after all (browser-confirmed, 20 items): https://techcommunity.microsoft.com/t5/s/gxcuf89792/rss/Category?category.id=SQL-Server ; it mixes forum questions with blog posts, keep only `/sql-server-blog/` links. Now in feeds.opml.
- _Authors to watch:_ **岳麓丹枫** on modb.pro [zh] (PostgreSQL incident forensics with full evidence chains; no `/u/` id captured, ledger keys to `modb.pro`); **ckpunT** (`habr.com/ru/users/ckpunt` `[solo]` [ru], tembo — Go HA agent with embedded Raft); **hirahara** (`zenn.dev/hirahara` `[solo]` [ja], TiDB→PG 18 cutover with verification code); **瑞蓝创软件** on open.oceanbase.com (services firm `[org]`, OceanBase tickets with clog evidence). Candidate fr/de outlets, unchecked feeds: Loxodata https://www.loxodata.com/post/ `[org]` [fr]; informatik-aktuell.de Datenbanken `[org]` [de] — both P3.
- _Classes resolved for ledger outlets seen this run (not promoted):_ modem.ai `[org]`, diffy-pick.com `[org]` (one visible author; owner may reclass to solo), paagman.dev `[solo]`, blog.arpe.io `[org]`, mikaelronstrom.blogspot.com `[solo]`, ushastry.blogspot.com `[solo]`, hatchet.run `[org]`, adpgtech.blogspot.com `[solo]`, andreas.scherbaum.la `[solo]`, devfieldnotes.dev `[solo]` (SEO), techtarget.com `[org]`, xata.io `[org]`, sqlmaxx.com `[org]` (SEO, hidden on Planet), people.planetpostgresql.org/devrim `[solo]`, habr.com/ru/companies/lemana_tech, lentatech, modusbi `[org]`, habr.com/ru/users/* `[solo]` (ckpunt, jony2good, reddice, torrmenad, corner324, hostes_io), modb.pro/u/15197 `[solo]`, tidb.net `[pipe]` (community hub), qiita.com/velodb_io `[org]`, zenn.dev/fusic, zenn.dev/inflab `[org]`, other qiita/zenn user accounts this run `[solo]`.
- _Status notes:_ the Nov 12 security release dominated (five independent CVE-2026-6460 posts). Quiet P1/P2 outlets — commandprompt.com (09-17), vondra.me (10-01), peter.eisentraut.org (10-09), rhaas.blogspot.com (10-30), thegresqlpost.org (09-29), brooker.co.za (10-23), cedardb (10-23), tapoueh (11-03), deferworks (11-04), databasearchitects (11-07), jfg-mysql (11-02), Bruce Momjian (11-04), Oracle Optimizer (05-06), smalldatum (06-20). `blog.pgxn.org/rss` still returns 0 items. heise, LinuxFr, Loxodata, fljd.in had nothing in window; Alibaba 数据库内核月报 has no 2026/11 issue yet. Carry-overs for next week (dated Nov 16 on the page): now-next.nl "invalid input syntax for type json, measured", MariaDB Foundation "From Big Iron to AMD EPYC". Business news this week (ClickHouse–Xata, EDB–Altinity) dropped as PRODUCT.

_Added 2026-11-23 (week of 2026-11-16), classed on entry:_
- **depthfirst.com/research** `[org]` — security-research firm publishing full exploit chains in database engines (a default-login-role → RCE chain in Postgres's MIN/MAX aggregate shortcut; MySQL, Oracle and ClickHouse chains too). Found via HN Algolia. Feed https://depthfirst.com/rss.xml (confirmed; mostly non-DB, filter). P3. https://depthfirst.com/research
- **zerodha.tech** `[org]` — trading-platform engineering blog; measured, open-source storage work with production numbers (Blobasaur: sharded-SQLite blob store behind the Redis Cluster protocol). Feed https://zerodha.tech/index.xml (CORS-open, confirmed). P3. https://zerodha.tech/
- **antithesis.com/blog** `[org]` — deterministic-simulation testing vendor; the Raft formal-model post published proof artifacts and upstream bug numbers. Substantive despite the vendor; no feed checked. P3. https://antithesis.com/blog/
- **Stormatics** — feed found for the P2 entry above: https://stormatics.tech/feed (confirmed, 10 items) — now in feeds.opml.
- _Authors to watch:_ **瓶盖吃芥末** on modb.pro [zh] (source-level PG incident series, "PG会话杀不掉"), **DarkAthena** on modb.pro [zh] (scripted Oracle-vs-domestic-engine comparisons), **nabeyan_dev** (`zenn.dev/nabeyan_dev` `[solo]`, reproduces release-note bugs in Docker), **avikmukherjee.com** `[solo]` (toy-reimplementation internals posts with randomized tests; no feed).
- _Classes resolved for ledger outlets seen this run (not promoted):_ jespino.github.io `[solo]`, progrium.xyz `[solo]`, percona.community `[org]`, blog.taadeem.net `[solo]`, signal18.io `[org]`, smokentar.com `[solo]`, rowstile.dev `[org]`, reindb.com `[org]`, revivedb.dev `[org]` (SEO bulk pages hidden on Planet), news.freshports.org `[solo]`, dev.to/floord `[solo]`, certuvia.com `[org]`, pgrs.net `[solo]`, github.com/pgaudit `[org]`, github.com/extenddb `[org]`, phoronix.com `[org]`, postgresql.org/about/news `[pipe]`, redict.io `[org]`, oodle.ai `[org]`, connor-mcdonald.com `[solo]`, habr.com/ru/users/* this run `[solo]`, zenn.dev/google_cloud_jp, zenn.dev/finatext, zenn.dev/loglass `[org]`, other zenn/qiita user accounts this run `[solo]`.
- _Status notes:_ PG19 GA week. Quiet P1/P2 outlets — commandprompt.com (09-17), vondra.me (10-01), peter.eisentraut.org (10-09), rhaas.blogspot.com (10-30), thegresqlpost.org (09-29), Bruce Momjian (11-04), crunchydata (09-02). Feeds needing attention: `cockroachlabs.com/blog/rss.xml` 404; `tanelpoder.com/index.xml` stale (newest 04-10 though the site posted 11-16); `hexacluster.ai/feed` and `blog.pgxn.org/rss` return 0 items; pgxn/percona.community/blog.taadeem.net have no working feed. jonathanlewis.wordpress.com newest 06-26 (not listed; don't add).

_Added 2026-11-30 (week of 2026-11-23), classed on entry:_
- **sajish85.github.io (Sajish Krishnan)** `[solo]` — measured HA-failover data-loss experiments across Patroni, pg_auto_failover and CloudNativePG (300 kill-the-primary runs, data on Zenodo). Hidden behind Planet short links; also posted to pgsql-general. Feed not checked (GitHub Pages; try `/feed.xml`). P2. https://sajish85.github.io/
- **jnidzwetzki.github.io (Jan Kristof Nidzwetzki)** `[solo]` — Postgres internals explainers from a contributor (memory ordering and barriers; MVCC/bloat). On Planet. Feed likely `/feed.xml`, unverified. P3. https://jnidzwetzki.github.io/
- **zenn.dev/t_azk** `[solo]` [ja] — catalog-level PostgreSQL gotchas, each reproduced on a stock server (default PUBLIC EXECUTE, aclexplode(NULL), EXCLUDE + NULL). Read via the Zenn topic API. P3. https://zenn.dev/t_azk
- **s2.dev/blog** `[org]` — streams-on-object-storage vendor; request-cost measurements (segment packing cut S3 PUTs >100×). Found via HN. P3. https://s2.dev/blog
- _Authors / outlets to watch:_ **shanurwan.github.io** `[solo]` (fault-injected CloudNativePG restore checks; dating inconsistent), **rishigoomar.com** `[solo]` (PG18→19 side-by-side measurements), **linkedin.com/blog/engineering** `[org]` (Oracle→MySQL live migration), **groundcover.com** `[org]` (ClickHouse ingestion with production numbers, product mix), **agent-swarm.dev** `[org]`, **github.com/zabaca** `[org]` (Peat, Neon-storage fork), **zenn.dev/ruke79**, **zenn.dev/tama_program**, **qiita.com/tm-onishi**, **habr.com/ru/users/illarimelan** `[solo]`; modb.pro authors **薛晓刚** (MySQL binlog forensics), **正大百年** (PanWeiDB/openGauss gs_rewind forensics), **我的数据库笔记**, **小番茄程序猿** (ledger keys to `modb.pro`).
- _Classes resolved for ledger outlets seen this run (not promoted):_ highavailabilitydata.com `[org]` (SEO bulk hidden on Planet), walstack.io `[org]` (SEO bulk, 24 hidden Planet ids), oreonit.com `[org]` (SEO), visualeaf.com `[org]` (SEO), reeve.page `[org]` (SEO error-message pages), pgcraftsman.io `[solo]` (vendor marketing), blog.rustprooflabs.com `[solo]`, ashutoshpg.blogspot.com `[solo]`, dimitrik.free.fr `[solo]`, proxysql.com `[org]`, remy.wang `[solo]`, gdb-engines.com `[solo]`, nubskr.com `[solo]`, slicker.me `[solo]`, inflextrace.com `[org]`, explainmeasured.com `[solo]`, alekseialeinikov.com `[solo]`, pglayers.github.io `[org]`, masondata.ai `[org]`, gnomon.bitsinfra.com `[org]`, incident.io `[org]`, awide.tech `[org]`, github.com/alessandroamormino `[solo]`, github.com/timescale, github.com/electric-sql, github.com/pgjdbc `[org]`, habr.com/ru/companies/rtlabs, flant, arenadata `[org]`, habr.com/ru/users/* this run `[solo]`, modb.pro/u/* `[solo]` unless an org account, open.oceanbase.com/blog `[org]`, other zenn/qiita user accounts this run `[solo]`.
- _Status notes:_ Thanksgiving week. Feeds needing attention: `boringsql.com/atom.xml` was stale (feeds.opml switched to its Planet tag feed); `cybertec-postgresql.com/en/feed/` stale (newest 11-10 while 11-19 and 11-24 posts exist) — read Cybertec via Planet; `aws.amazon.com/blogs/database/feed/` redirects to `/ru/` from the stand; `devblogs.microsoft.com/azure-sql/feed/` needs `document.body.innerText` instead of XHR; `mongodb.com/company/blog/technical` 404s too. Quiet: blog.pgxn.org (0 items), exobench.ai (10-13), thegresqlpost.org (09-29), commandprompt (09-17), rhaas (10-30), momjian (11-04), Oracle Optimizer (05-06), smalldatum (06-19). `dimitrik.free.fr` refused connections (MySQL 8.4 vs MariaDB 12.3 benchmark, Nov 23 — unread). Missed by the 11-16 issue (now out of window): frn.sh "A short history of read streams in Postgres" (11-22), Databricks "Why PostgreSQL 19 shipped late" (11-19). Carry-over: OceanBase blog plan-reuse post (createTime 11-30).

_Added 2026-12-07 (week of 2026-11-30), classed on entry:_
- **zenn.dev/takaidohigasi (Maeda Atsushi, Mercari DBRE)** `[solo]` [ja] — TiDB/ProxySQL incident write-ups traced to source with upstream bug reports (proxysql#6620). Read via the Zenn topic API. P3.
- **qiita.com/kubo4ka** `[solo]` [ja] — reproducible PostgreSQL 18 internals experiments (forced XID wraparound with consume_xids, pg_surgery). Qiita tag API. P3.
- **zenn.dev/khaq** `[solo]` [ja] — protocol-level, measured AWS/MySQL write-ups (RDS Proxy pinning from database/sql's ErrSkip fallback). P3.
- **morainedb.com/blog** `[org]` — DuckLake catalog on SlateDB/object storage, with measured commit latencies. Feed not checked. P3.
- **ducklabs.com/news** `[org]` — the DuckDB company's announcements with architecture and benchmark detail (distributed DuckDB). No feed found. P3.
- **getstream.io/blog** `[org]` — first-hand RDS → CloudNativePG migration engineering. P3.
- _Feeds:_ P1/P2 outlets now in feeds.opml — jnidzwetzki.github.io/feed.xml, sajish85.github.io/feed.xml, richyen.com/feed.xml, percona.community/index.xml, blog.vonng.com/en/index.xml, loxodata.com/post/index.xml; Robert Haas switched to rhaas.dev/rss.xml. Returned 0 items this run (check, don't drop yet): theconsensus.dev/feed.xml, tigerdata.com/blog/rss.xml, incident.io/blog/rss.xml, hexacluster.ai/feed, pgcraftsman.io/index.xml.
- _Authors to watch:_ **DarkAthena** on modb.pro [zh] (GaussDB planner/PL bugs root-caused by source and disassembly), **神经兮兮哇** on modb.pro [zh] (PanWeiDB incident reviews).
- _Classes resolved for ledger outlets seen this run (not promoted):_ datadoghq.com `[org]`, circleback.ai `[org]`, dolthub.com `[org]`, beam.apache.org `[org]`, hackernoon.com `[pipe]` (multi-author platform), databaserookies.wordpress.com `[solo]`, dozent.net `[solo]`, jbitc.de `[solo]`, npgsqlrest.github.io `[solo]`, visualeaf.com `[org]`, ladybugdb.com `[org]`, villagesql.com `[org]`, workerd.dev `[org]`, anthropic.com `[org]`, blog.bosun.ai `[org]`, markwylde.com `[solo]`, daemonology.net `[solo]`, github.com/zkaoudi `[org]`; GitHub release outlets `[org]`: citusdata, dalibo, hypopg, wal-g, timescale, tigerbeetle, apache, redis, mooncake-labs, postgrest, pgdogdev, cloudnative-pg; `[solo]`: progrium, darold, okbob, porsager, tktech.
- _Status notes:_ re:Invent week. Quiet P1/P2 outlets — smalldatum.blogspot.com (06-20), crunchydata.com (09-02), commandprompt.com (09-17), markwkm.blogspot.com (09-19), thegresqlpost.org (09-29), Bruce Momjian (11-04), mehmetince.net (11-09), malisper.me (11-12), AWS Database blog (11-19), Jepsen (10-31), Oracle Optimizer blog (05-06). EDB's feed was all PR this week; jbitc.de dumped ~14 back-catalog posts onto Planet behind hidden short links. Nothing in window in German (heise, credativ).
