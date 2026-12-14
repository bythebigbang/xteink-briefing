# DAILY_RUN: Z's Xteink briefing (publish by 4:30 AM Central)

Goal: one EPUB 2 per day at https://bythebigbang.github.io/xteink-briefing/ (feed: opds.xml). Repo: github.com/bythebigbang/xteink-briefing (public, Pages from root of main).
Working dir: /workspace/xteink-briefing/. Never invent facts, posts, prayers, deadlines or fees.

## Content scope (Z, Dec 13, 2026, 9:23 PM, plus the Morning prayer addition)
Chapters, in this order:
1. **Morning prayer**: one traditional Catholic prayer from prayers.json, picked by date (index = date.toordinal() % number of prayers). The build adds it automatically; do not write or paraphrase prayers. Optional "prayer_reflection": one short line tied to the saint/feast of the day, ONLY if grounded in fetched text; otherwise omit it.
2. **Weather**: Bixby, OK forecast and active alerts (automatic from NWS).
3. **Local**: Bixby, Tulsa, Broken Arrow (and eastern Oklahoma weather/safety). Include scary or safety items: crime, closures, severe weather, recalls, boil orders. Plus 0-1 major recall.
4. **National and World**: important national and world news.
5. **Health and fitness**: 2-4 items. No supplement hype, miracle cures or diet fads.
6. **Tech**: 2-4 items.
7. **Conservative issues**: 2-4 items from the conservative feeds (politics, policy, culture). Report what the source says; don't editorialize.
8. **The Pulse**: 2-3 short plain-prose paragraphs on what people on X are talking about right now. No links, no post URLs, no @handles.
9. **Catholic**: feast/saint of the day line plus 3-4 Catholic headlines. NO Mass reading citations (removed at Z's request).
10. **Writing calls**: 4-6 open poetry/writing calls, contests and reading periods: name, deadline, fee, one-line fit. Mark calls that could fit her childhood memoir vignettes (childhood_fit true). No links.

Excluded everywhere: Cherokee Nation news, Z's personal schedule, family items, SNHU/school (removed), Mass reading citations (removed), the old "Off X" post list (removed). No URLs anywhere in the issue; the build strips URLs and @handles, but don't write them. Name the publisher instead.

## 1. Fetch (deterministic, no AI)
    cd /workspace/xteink-briefing && D=$(TZ=America/Chicago date +%F) && python3 fetch_sources.py $D
Writes data/$D/auto.json: NWS weather plus alerts, USCCB feast name (feast.feast), Catholic feeds, candidates for safety (local), recalls, national, world, health, tech, conservative (title, source, url/real_url, published, summary from the publisher's own description where available), feed_status (item count per feed; 0 means a feed failed), and writing_calls (parsed NewPages roundup, contests and calls; page text saved in data/$D/sources/writing_*.txt).

## 2. Curate (the only AI step, one pass) -> data/$D/curated.json
Back up nothing; just write the file. Keys (see data/2026-12-14/curated.json as the model):
- local: 3-5 items {topic, title, summary, source}. topic "Local" for news, "Recalls" for a recall. Local items must be about Bixby, Tulsa, Broken Arrow or eastern Oklahoma. Safety items first. If nothing notable is local, include fewer; don't pad.
- national_world: 3-5 items {topic: "National" | "World", title, summary, source}. Order National then World.
- health, tech, conservative: 2-4 items each {title, summary, source}.
- pulse: list of 2-3 short paragraphs (strings), plain prose.
- feast_note: one line about the saint/feast only if sure; otherwise "".
- catholic_news: 3-4 items {title, summary, source} from auto.json catholic_news.
- writing_calls: 4-6 items {name, deadline, fee, fit, childhood_fit, source}.
- prayer_reflection: optional, usually omit.
Summaries: 1-3 sentences taken only from the item's fetched summary or the publisher page's description/first paragraphs: python3 -c "from gnews_resolve import lead; print(lead(URL))" (resolve() in gnews_resolve.py decodes Google News links). Name the publisher in source. Skip aggregators, betting/odds pages, obituaries lists, clickbait and sports scores unless genuinely major. Don't repeat the same story across sections.

### The Pulse (X)
1. x.getTrendsByWoeid({woeid: 23424977, max_trends: 30, "trend.fields": ["trend_name","tweet_count"]}). Save to data/$D/x_trends.json.
2. Group the trends (a game, a show, a person). Pick the 3-4 biggest conversations, preferring ones that aren't obvious from the name alone.
3. For each, one x.searchPostsAll({query, start_time: now minus 12h, max_results: 20, sort_order: "relevancy", "post.fields": ["created_at","public_metrics","note_post"]}); read note_post.text (long posts) or text. Save results to data/$D/x_pulse_searches.json.
4. If a trend name is ambiguous (a bare first name, a common word), use one x.searchNews({query, max_age_hours: 24, max_results: 5, "news.fields": ["name","summary","hook"]}) to see what it refers to.
5. Write 2-3 paragraphs describing what people are discussing and the gist of the reactions you actually read. Summarize only what was read; never invent posts, quotes or numbers. No links, URLs or @handles. Don't quote crude posts.

### Writing calls
- Use auto.json writing_calls (NewPages Where to Submit roundup, Writing Contests, Calls for Submissions). Full text is in data/$D/sources/writing_*.txt; grep it for details (e.g. grep -n -i -B3 -A12 spangler data/$D/sources/writing_contests.txt).
- Plus up to 2 X searches, text only (never copy links): start_time = now minus 7 days, sort_order recency, max_results 25, "post.fields": ["created_at","note_post"].
  poetry_orgs: (from:newpages OR from:PoetsandWriters OR from:poetryfound OR from:poetsorg OR from:Poetry_Mag) (submissions OR "call for" OR "reading period" OR contest OR deadline OR prize) -is:retweet -is:reply
  childhood (optional): (poetry OR poems OR memoir) (childhood OR memoir) (submissions OR contest OR "reading period") -is:retweet lang:en
- Only calls open on the issue date with a deadline after it (or rolling). Copy deadline and fee exactly as the source states them; if the fee isn't stated, write "fee not stated". Prefer poetry, essays and creative nonfiction/memoir; skip calls limited to students, high schoolers, or groups Z isn't part of when the limit is stated.
- childhood_fit true only when the call is about childhood or explicitly takes memoir/creative nonfiction that vignettes could fit. The Holden Vaughn Spangler Award (MUSE, Riverside City College) is the model: poems about a child or childhood.
- source = where you read it ("NewPages", "MUSE / NewPages").

X budget: about 1 trends call + 3-4 Pulse searches (+1 news lookup) + 1-2 writing-call searches = about 6-8 X reads. X limit is 30 reads/min and 1000/day. Do not loop or paginate.
If the agent step is skipped or fails, still run step 3: sections fall back to the publishers' feed text, and The Pulse and Writing calls say they are unavailable.

## 3. Build and validate
    python3 build_briefing.py $D            # writes site/Briefing-$D.epub, site/opds.xml, site/index.html; keeps only the latest 3 EPUBs in site/
    tools/jdk-17.0.21.1+2-jre/bin/java -jar tools/epubcheck-5.4.0/epubcheck.jar site/Briefing-$D.epub | tail -3
Must say 0 errors. If tools/ is missing (box replaced): download a Temurin 17 JRE and epubcheck 5.4.0 into tools/ again.
Quick content check (should print nothing; the two w3.org namespace/DOCTYPE strings in each file header are ignored):
    rm -rf /tmp/bx && mkdir /tmp/bx && cd /tmp/bx && unzip -q /workspace/xteink-briefing/site/Briefing-$D.epub && grep -h -o -E "https?://[^\"' <]*|@[A-Za-z0-9_]{3,}|Mass readings|Off X|SNHU" OEBPS/ch*.xhtml | grep -v -E "^http://www.w3.org/(1999/xhtml|TR/xhtml11/DTD/xhtml11.dtd)$"; cd /workspace/xteink-briefing
Also confirm the chapters are in the order above (the build prints the chapter list).
prayers.json holds the verified prayer texts and their sources. Never edit prayer wording; add a prayer only after checking it against USCCB, EWTN, the Vatican or a Catholic publisher, and record the source.

## 4. Publish with git/gh on the box (one command)
    bash /workspace/xteink-briefing/publish.sh $D
It clones bythebigbang/xteink-briefing into repo/ if missing (or pulls main), copies site/Briefing-*.epub, opds.xml, index.html, DAILY_RUN.md and .nojekyll into repo/, deletes dated EPUBs beyond the latest 3 in repo/ and site/, commits "Briefing $D" and pushes to main. Only these public files go into the repo; scripts and data stay out of it.
Uses the box gh login (bythebigbang). If gh is logged out or the push fails, stop and report it; do not use other credentials.
Pages is enabled from main, root. It stays on.

## 5. Verify (must pass before you finish)
    for f in opds.xml Briefing-$D.epub; do curl -sIL -m 20 https://bythebigbang.github.io/xteink-briefing/$f | grep -iE "^(HTTP|content-type|content-length)"; done
Need HTTP 200. Expected content types: opds.xml = application/xml or text/xml, EPUB = application/epub+zip (or application/octet-stream). Retry every 30 s for up to about 8 min (Pages takes 1-5 min). Also: curl -s .../opds.xml | grep -c Briefing-$D.epub must be 1, and the EPUB must start with PK (curl -s URL | head -c 2).
Pass = both 200 and opds lists today's file. Failing the 4:30 AM deadline: report it, do not rebuild repeatedly.

## 6. Report (3 lines)
Issue date, epubcheck result, verification result and the commit URL. Mention any section that fell back or was skipped, and any feed with 0 items in feed_status.

## Schedule and cost
Run at about 3:30 AM Central: fetch under 1 min, curation 1 agent pass (about 6-8 X reads plus reading auto.json and the writing-call text), build 5 s, publish plus verify 3-5 min. Leaves 45+ min of slack before 4:30 AM.
