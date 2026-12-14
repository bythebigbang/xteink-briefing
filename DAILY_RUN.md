# DAILY_RUN: Z's Xteink briefing (publish by 4:30 AM Central)

Goal: one EPUB 2 per day at https://bythebigbang.github.io/xteink-briefing/ (feed: opds.xml). Repo: github.com/bythebigbang/xteink-briefing (public, Pages from root of main).
Working dir: /workspace/xteink-briefing/. Never put personal schedule or family items in the issue. Never invent facts, posts or deadlines.
Content scope (Z, Dec 13): NO Cherokee Nation content anywhere. News = trending/viral, important national and world news, local safety (Bixby, Tulsa, Broken Arrow: severe weather, crime, closures, recalls, boil orders). Catholic chapter = feast, readings, Catholic headlines. Off X = her businesses only. Weather, feast/readings and SNHU dates stay.

## 1. Fetch (deterministic, no AI)
    cd /workspace/xteink-briefing && D=$(TZ=America/Chicago date +%F) && python3 fetch_sources.py $D
Writes data/$D/auto.json: NWS weather plus active alerts, USCCB reading citations, Catholic feeds, and candidate news for safety, recalls, national, world, trending (each item has title, source, url, published, and a summary taken from the publisher's own description where available).

## 2. Curate (the only AI step) -> data/$D/curated.json
Write the file with these keys (copy the structure of data/2026-12-14/curated.json):
- news: 7-9 items {topic, title, summary, source}. Order: Local safety (1-3), Recalls (0-1), National (2), World (1-2), Trending (1). Summary = 1-3 sentences taken only from the item's fetched summary or the first paragraphs of the publisher page (python3 -c "from gnews_resolve import lead; print(lead(URL))"; resolve() decodes Google News links). Name the publisher in source. Skip aggregators/gambling/clickbait. Local-safety items must be from Bixby/Tulsa/Broken Arrow/eastern OK; if nothing scary is local, say nothing, do not pad.
- Trending: one item. Get X US trends with x.getTrendsByWoeid({woeid:23424977,max_trends:15}); cross-check with the trending candidates (Google Trends). Report names only, plus one grounded story if notable.
- catholic_news: 3-4 items {title, summary, source} from auto.json catholic_news (or NPR/BBC items about the Church).
- feast_note: one line about the saint/feast only if you are sure of it; otherwise "".
- off_x: 4-6 items {area, when, handle, summary, url}. Areas, in order: "Bookkeeping and tax", "PC Retro Shop and retro tech", "Common Table Foundation and nonprofits", "Poetry calls". Use x.searchPostsAll with start_time = now minus 72h, sort_order recency, expansions ["author_id"], "user.fields" ["username"] (NOT author_id in post.fields). About 7 searches, one per line below, from: queries on official accounts:
  tax: (from:IRStaxpros OR from:IRSsmallbiz OR from:IRSnews OR from:IRS OR from:AICPA OR from:QuickBooks OR from:NAEAtweets) -is:retweet -is:reply
  tax2: ("enrolled agent" OR "EA exam" OR "QuickBooks") (from:NAEAtweets OR from:QuickBooks OR from:Intuit OR from:AccountingToday OR from:CPAPracticeAdv) -is:retweet
  pc: (from:liliputing OR from:ArsTechnica OR from:vcfed OR from:theregister OR from:PCMag OR from:LGR) (Windows OR refurbished OR retro OR vintage OR "PC repair" OR "right to repair") -is:retweet -is:reply
  pc2: ("retro computing" OR "vintage computer" OR "Windows 10") -is:retweet -is:reply lang:en has:links
  np: (from:Philanthropy OR from:npquarterly OR from:candidDOTorg OR from:Feeding_America OR from:GrantStation) -is:retweet -is:reply
  tulsa: ("Community Food Bank of Eastern Oklahoma" OR "Food Bank of Eastern Oklahoma" OR "Tulsa food bank" OR "Tulsa nonprofit") -is:retweet lang:en
  poetry: (from:newpages OR from:PoetsandWriters OR from:poetryfound OR from:poetsorg OR from:Poetry_Mag) (submissions OR "call for" OR "reading period" OR contest OR deadline OR prize) -is:retweet -is:reply
  Then re-read the chosen posts with x.getPostsByIds (post.fields ["created_at","text"]; use note_tweet.text when present) and write summaries only from that text. Skip hype, engagement bait, spam, promo. 'when' = date posted (Central). url = https://x.com/<handle>/status/<id>.
- off_x_empty: list of strings, e.g. ["Nothing notable found on QuickBooks or the EA exam in this run."] for areas with nothing.
Limits: X is 30 reads/min and 1000/day; this uses about 100 post reads per run. Do not loop.
If the agent step is skipped or fails, still run step 3: it falls back to feed text only and Off X is empty.

## 3. Build and validate
    python3 build_briefing.py $D            # writes site/Briefing-$D.epub, site/opds.xml, site/index.html; keeps only the latest 3 EPUBs in site/
    tools/jdk-17.0.21.1+2-jre/bin/java -jar tools/epubcheck-5.4.0/epubcheck.jar site/Briefing-$D.epub | tail -3
Must say 0 errors. If tools/ is missing (box replaced): download a Temurin 17 JRE and epubcheck 5.4.0 into tools/ again.
SNHU dates live in school.json (copied from /workspace/snhu notes). Update that file when the module changes; never add a date that is not in Brightspace.

## 4. Publish with git/gh on the box (one command)
    bash /workspace/xteink-briefing/publish.sh $D
It clones bythebigbang/xteink-briefing into repo/ if missing (or pulls main), copies site/Briefing-*.epub, opds.xml, index.html, DAILY_RUN.md and .nojekyll into repo/, deletes dated EPUBs beyond the latest 3 in repo/ and site/, commits "Briefing $D" and pushes to main. Only these public files go into the repo; scripts and data stay out of it.
Uses the box gh login (bythebigbang). If gh is logged out or the push fails, stop and report it; do not use other credentials.
Pages is enabled from main, root. It stays on.

## 5. Verify (must pass before you finish)
    for f in opds.xml Briefing-$D.epub; do curl -sIL -m 20 https://bythebigbang.github.io/xteink-briefing/$f | grep -iE "^(HTTP|content-type|content-length)"; done
Need HTTP 200. Expected content types: opds.xml = application/xml or text/xml (GitHub Pages guesses from extension; CrossPoint only needs a parseable body), EPUB = application/epub+zip (or application/octet-stream, which works too). Retry every 30 s for up to about 8 min (Pages takes 1-5 min). Also: curl -s .../opds.xml | grep -c Briefing-$D.epub must be 1, and the EPUB must start with PK (curl -s URL | head -c 2).
Pass = both 200 and opds lists today's file. Failing the 4:30 AM deadline: report it, do not rebuild repeatedly.

## 6. Report (3 lines)
Issue date, epubcheck result, verification result and the commit URL. Mention any section that fell back or was skipped.

## Schedule and cost
Run at 3:30 AM Central: fetch about 1 min, curation 1 agent turn (about 20 tool calls, about 100 X reads), build 5 s, publish plus verify 3-5 min. Leaves 45+ min of slack before 4:30 AM.
