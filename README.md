# youtube-transcript-cloud: youtube-transcript that works in production

The [youtube-transcript](https://github.com/Kakulukian/youtube-transcript) npm package fetches captions straight from YouTube, from wherever your code runs. That works on your laptop. But YouTube distrusts cloud IPs (Vercel, AWS Lambda, Render, Railway, Fly, Google Cloud), so in production it often throws `YoutubeTranscriptDisabledError` for videos that do have captions, or returns nothing. See its issues ["Doesn't work in production"](https://github.com/Kakulukian/youtube-transcript/issues/38) and ["works locally but throws YoutubeTranscriptDisabledError on Render"](https://github.com/Kakulukian/youtube-transcript/issues/54).

**youtube-transcript-cloud keeps the same API, output and error classes, so your code doesn't change.** Each request runs on a hosted transcript API that deals with YouTube's blocks, so it behaves the same everywhere.

```diff
- import { YoutubeTranscript } from 'youtube-transcript';
+ import { YoutubeTranscript } from 'youtube-transcript-cloud';
```

## Install

```bash
npm install youtube-transcript-cloud
```

You need an Apify API token: create a [free Apify account](https://console.apify.com/sign-up), copy the token from [Settings → API & Integrations](https://console.apify.com/settings/integrations) and set `APIFY_TOKEN` (for example in your Vercel project's environment variables), or pass `{ apifyToken }`.

## Use it exactly like youtube-transcript

```js
import { YoutubeTranscript, fetchTranscript } from 'youtube-transcript-cloud';   // or require('youtube-transcript-cloud')

const transcript = await YoutubeTranscript.fetchTranscript('https://www.youtube.com/watch?v=dQw4w9WgXcQ', { lang: 'en' });
// [{ text: '[♪♪♪]', duration: 1680, offset: 1360, lang: 'en' }, ...]   offset and duration in milliseconds, as in youtube-transcript 1.3

const text = transcript.map((s) => s.text).join(' ');
```

The same error classes are exported and thrown in the same situations: `YoutubeTranscriptDisabledError`, `YoutubeTranscriptVideoUnavailableError`, `YoutubeTranscriptNotAvailableError`, `YoutubeTranscriptNotAvailableLanguageError` (with the available languages) and `YoutubeTranscriptError`. TypeScript types are included.

**Extra:** `YoutubeTranscript.fetchTranscripts(['id1', 'id2', …])` gets many videos in one request. It's faster and cheaper than a loop, and resolves to `{ [videoId]: transcript or error }`.

## Differences

| | youtube-transcript | youtube-transcript-cloud |
|---|---|---|
| Works from cloud servers | Often blocked | Yes |
| No `lang` given | First caption track (can be any language) | English when available, else the first track |
| `lang: 'en-GB'` | Exact code match only | Matches an `en` track too |
| Shorts and live URLs | Not parsed | Parsed |
| Speed | Under a second when not blocked | About 2–6 seconds per request |
| Cost | Free | $1.50 per 1,000 transcripts on your Apify account (videos without captions are free; the free plan's $5 monthly credit covers about 3,300) |

## How it works

`fetchTranscript()` calls [YouTube Transcript Scraper](https://apify.com/automationnation/youtube-transcript-scraper) through Apify's `run-sync-get-dataset-items` endpoint with your token. There's no other dependency. The same Actor also takes channel and playlist URLs, translations and plain-text output if you call it directly. For Python, see [youtube-transcript-cloud](https://github.com/retracn/youtube-transcript-cloud), the same idea for youtube-transcript-api.

Disclosure: I maintain the Actor this package calls. MIT licensed. Not affiliated with YouTube or with youtube-transcript.

## Related drop-ins

Other free, open-source fixes for popular libraries that broke, all by the same author:

| Fixes | Install |
|---|---|
| [pytrends without 429 errors](https://github.com/retracn/pytrends-cloud) | `pip install pytrends-apify` |
| [youtube-transcript-api that works on servers](https://github.com/retracn/youtube-transcript-cloud) | `pip install youtube-transcript-apify` |
| [googlesearch-python with results again](https://github.com/retracn/googlesearch-cloud) | `pip install googlesearch-cloud` |
| [youtube-search-python without the httpx proxies error](https://github.com/retracn/youtube-search-cloud) | `pip install youtube-search-cloud` |
| [JobSpy with Google Jobs working](https://github.com/retracn/jobspy-google) | `pip install jobspy-google` |
| [fast-flights without Google blocks](https://github.com/retracn/fast-flights-cloud) | `pip install fast-flights-cloud` |
| [google-trends-api with dailyTrends working](https://github.com/retracn/google-trends-api-cloud) | `npm install google-trends-api-cloud` |
| [app-store-scraper reviews past 500](https://github.com/retracn/app-store-scraper-cloud) | `npm install app-store-scraper-cloud` |
| [Amadeus flight search after the shutdown](https://github.com/retracn/amadeus-cloud) | `npm install amadeus-cloud` |

Prefer one connection for AI agents? The [AutomationNation MCP server](https://github.com/retracn/automationnation-mcp) gives Claude, Cursor and ChatGPT the same data as tools.
