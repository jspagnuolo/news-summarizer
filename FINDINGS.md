# Findings and Paths Forward

Written 2026-12-06, two months after the pipeline stopped. This is a retrospective on v1 and a parking spot for ideas. Nothing here is committed work; the project is a curiosity and may not be picked up again.

## What v1 was

A daily Cloudflare Worker that, per topic, pulled about 20 headlines from two Google News RSS feeds, asked GPT-4o-mini to write "side A says / side B says" bullets, and published them to the Hugo site.

- Ran 2025-10-11 to 2026-10-03.
- About 975 summaries across five topics: Venezuela, US–China, China–Japan, China–Taiwan, India–Pakistan.
- Original goal: compare what US/English media reports with what local populations report and how they see events. Venezuela was chosen because of co-workers there at the time.
- Intended use was a daily skim. In practice it was not read.

## What we found

Based on a structural look at the repo (two Venezuela records, `config/topics.json`, the prompt in `worker/index.js`, git history). No analysis of the content was done.

1. **The summaries are paraphrased headlines.** The model received only title, source, date and the RSS description for each article. No article text was fetched or stored. For Google News RSS the description is believed to be little more than the headline again (not confirmed against a raw feed item).
2. **"Local" and "US" were really two Google News locales.** The perspective label follows the feed, not the outlet. In the 2026-09-15 Venezuela record, the "Venezuelan" bucket included NYT en Español, El País, El Tiempo and a Miami Cuban outlet, while the "US" bucket included teleSUR English, Orinoco Tribune and Fight Back! News.
3. **"Local-language" was only true for Venezuela.** The China side was a `site:` query over English-language state outlets plus SCMP. Japan and Taiwan were switched to English sources on 2025-11-22.
4. **Coverage was dense, then collapsed.** Venezuela is near-complete from October 2025 through April 2026 (December and January are 31/31), then drops to 15, 6, 4, 1, 9 and 2 records a month. The other four topics start around 2025-11-22 and follow the same pattern.
5. **The pipeline changed during the run.** Feeds, prompt and deduplication were changed through late November 2025 (dedup was disabled on 2025-11-22). The earliest records are single-perspective NewsAPI output with off-topic articles. Git history timestamps every change.
6. **The prompt shapes the result.** It asks for per-perspective takeaways and a neutral synthesis, so the model may both invent contrast and smooth it away. In the sampled September 2026 record the two perspective sections were near-paraphrases.
7. **Article links are Google News redirect URLs.** Whether they still resolve to the original articles was not tested.

## Conclusion

The archive's value is small. What it holds (dated headlines with outlet names) is a thin subset of what public news archives already keep, with full text. What v1 does leave behind:

- A starting list of Venezuelan and regional outlets.
- The lessons above.
- A daily digest was the wrong product; it went unread.

## What "perspective" should mean next time

"Local" is not one group. For Venezuela the press splits into at least:

- State media
- Opposition media inside the country
- Exile media (Miami, Bogotá and similar)

These likely disagree with each other more than with US media. Any future work should keep them as separate groups and compare each against US/English media, with outlets hand-picked and tagged, not chosen by a search ranking.

News coverage is also not the same as what a population thinks. If the real interest is lived experience (what the co-workers saw), news may not capture it.

## Paths forward

### Option A: stop here

Reasonable. The curiosity may be satisfied by knowing what v1 did and did not collect.

### Option B: one-off retrospective study (recommended if anything is done)

Skip building a pipeline and use public archives for a period that has already happened.

1. Scope: Venezuela, October 2025 to April 2026 (the US military buildup, Maduro's removal in January 2026, the aftermath).
2. Hand-pick about 10–15 outlets per group: state, opposition, exile, US.
3. Pull full article text from public archives.
4. Compare what each group covered, what it ignored, and the words it used for the same events.

Candidate archives, listed from memory and not yet verified for availability or coverage of these dates:

- **GDELT**: index of worldwide news by outlet, country, language, date and URL.
- **Common Crawl News** and the **Wayback Machine**: full article text.
- **Media Cloud**: research tool for cross-country media comparison.

First step if this is picked up: confirm those archives actually hold the chosen outlets for the chosen months. That is a small test and decides whether the study is possible.

### Option C: live v2

Only worth building if Option B finds something interesting, because B would show exactly what to collect. If built, it should:

- Use fixed outlet panels tagged by group, not Google News rankings.
- Store full article text at fetch time.
- Version the prompt and config alongside each output.
- Alert on outages.
- Not be a daily digest, unless a reason to read one daily appears.

## Open questions

- Is the interest in media coverage, or in what people there actually experienced?
- Is a one-off study enough, or is something ongoing wanted?
- Do the other four topics matter, or was Venezuela the only one with a personal reason behind it?
