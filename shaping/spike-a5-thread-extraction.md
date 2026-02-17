# A5 Spike: Tweet Thread Extraction

## Context

Shape A currently extracts X articles (long-form Draft.js content via `TweetResultByRestId`). Thread export (V7) would expand this to tweet threads — chains of self-replies that form a narrative. Threads are the dominant content format on X, vastly outnumbering articles.

## Goal

Understand how threads work technically on X's API, how the tweet content model differs from articles, and what rendering approach produces readable thread PDFs.

## Questions & Answers

### A5-Q1: How do you fetch a complete thread from the X API?

**Resolved.** Use the **`TweetDetail`** GraphQL endpoint — a separate operation from the existing `TweetResultByRestId`.

**Endpoint:**

```
GET https://x.com/i/api/graphql/{queryId}/TweetDetail?variables={...}&features={...}&fieldToggles={...}
```

**Variables:**

```json
{
  "focalTweetId": "<tweet_id>",
  "referrer": "profile",
  "with_rux_injections": false,
  "includePromotedContent": false,
  "withCommunity": true,
  "withQuickPromoteEligibilityTweetFields": false,
  "withBirdwatchNotes": true,
  "withVoice": true,
  "withV2Timeline": true
}
```

The key variable is `focalTweetId` (vs `tweetId` used by `TweetResultByRestId`). The response automatically includes **all ancestor tweets** in the self-reply chain above the focal tweet. To get the complete thread:

1. Call `TweetDetail` with the **last tweet** in the thread as the focal tweet.
2. All ancestors are returned as `tweet-{id}` entries in chronological order.
3. Reply threads from other users appear below as `conversationthread-{id}` entries (can be filtered out).

**Authentication:** Identical to `TweetResultByRestId` — same bearer token, same `auth_token` + `ct0` cookies, same headers. The existing `setHeaders()` function in `client.go` works unchanged.

**Feature flags:** The same `features` map used for `TweetResultByRestId` is compatible with `TweetDetail`.

**Field toggles:** Same as articles, plus we keep `withArticleRichContentState: true` so article-tweets in threads are also fetched with full content.

**Finding the last tweet:** Given any tweet URL in a thread, we may not know if it's the last tweet. Two strategies:

- **Strategy A (recommended):** Call `TweetDetail` with the given tweet ID. Examine the entries — if there are `conversationthread-*` modules containing self-replies by the same author below the focal tweet, those are continuations. Extract the last self-reply tweet ID and make a second call with that as the focal tweet. Repeat until no more self-replies exist below.
- **Strategy B:** Just use whatever tweet the user gave us. The response includes all ancestors above + the focal tweet + any reply context below. Filter to self-replies only. This may miss later tweets in the thread, but covers the common case where users share the last tweet.

Recommendation: Start with **Strategy B** (simpler, works for most cases) and iterate to Strategy A if needed.

**Single request in most cases:** For threads where the user provides the last (or any) tweet URL, one `TweetDetail` call is sufficient. The response includes the full ancestor chain.

**Sources:**

- [gallery-dl twitter.py](https://github.com/mikf/gallery-dl/blob/master/gallery_dl/extractor/twitter.py) — uses `TweetDetail` with `threaded_conversation_with_injections_v2`
- [twscrape](https://github.com/vladkens/twscrape) — `tweet_details()` method with same endpoint
- [API Design of X Home Timeline (Trekhleb)](https://trekhleb.dev/blog/2024/api-design-x-home-timeline/) — full TypeScript type definitions for the response

---

### A5-Q2: How do you identify all tweets in a thread?

**Resolved.** The `TweetDetail` response organizes entries in this order:

```
data.threaded_conversation_with_injections_v2.instructions[0].entries[]
```

Each entry has an `entryId` and a `content` object:

| Entry type         | `entryId` pattern         | Description                                |
| ------------------ | ------------------------- | ------------------------------------------ |
| **TimelineItem**   | `tweet-{id}`              | Individual tweet (ancestors + focal tweet) |
| **TimelineModule** | `conversationthread-{id}` | Reply thread group (other users' replies)  |
| **TimelineCursor** | `cursor-bottom-{id}`      | Pagination cursor for loading more replies |

**Response structure:**

```
TimelineAddEntries.entries:
  ├─ tweet-{root_id}        ← Root tweet (oldest ancestor)
  ├─ tweet-{reply_1_id}     ← First self-reply
  ├─ tweet-{reply_2_id}     ← Second self-reply (focal tweet)
  ├─ conversationthread-*   ← Replies from other users (skip these)
  └─ cursor-bottom-*        ← Pagination cursor (skip)
```

**Filtering algorithm:**

1. Parse the `instructions` array, find `TimelineAddEntries`.
2. Iterate `entries[]`, collect all with `entryId` starting with `"tweet-"`.
3. For each, extract the `Tweet` object from `content.itemContent.tweet_results.result`.
4. Filter to tweets where `legacy.conversation_id_str` matches the root tweet's ID **and** the author's `screen_name` matches the focal tweet's author.
5. Order by `rest_id` (snowflake IDs are chronologically sortable).

This gives the complete self-reply chain — the "thread" — in chronological order, excluding replies from other users.

**Handling `TweetWithVisibilityResults`:** Some tweets are wrapped in a `TweetWithVisibilityResults` type (for tweets with limited visibility). The actual tweet is at `.tweet` within that wrapper. gallery-dl and twscrape both handle this case.

---

### A5-Q3: How does the tweet content model differ from the article content model?

**Resolved.** The models are fundamentally different but can be mapped to the existing block model.

**Article content (current):**

- Draft.js `RawDraftContentState` with typed blocks (`unstyled`, `header-one`, `code-block`, `atomic`, `blockquote`, `*-list-item`)
- `InlineStyleRanges` for formatting (BOLD, ITALIC, CODE, STRIKETHROUGH, UNDERLINE)
- `EntityRanges` referencing an `EntityMap` (LINK, IMAGE, MEDIA, MENTION, HASHTAG, TWEMOJI)
- Rich structured content designed for long-form articles

**Tweet content:**

- **Short tweets (≤280 chars):** `legacy.full_text` — plain text with `entities` and `extended_entities`
- **Long tweets (>280 chars, X Premium):** `note_tweet.text` — full text with `richtext_tags` for inline formatting
- **Entities (in `legacy.entities`):**
  - `urls[]` — `{url, expanded_url, display_url, indices: [start, end]}`
  - `user_mentions[]` — `{screen_name, name, id_str, indices: [start, end]}`
  - `hashtags[]` — `{text, indices: [start, end]}`
  - `media[]` — basic media reference (use `extended_entities` instead for full data)
- **Extended entities (in `legacy.extended_entities`):**
  - `media[]` — `{type: "photo"|"video"|"animated_gif", media_url_https, sizes, video_info?}`
  - Up to 4 photos, or 1 video, or 1 GIF per tweet
- **Rich text formatting (in `note_tweet.richtext_tags`):**
  - `{from_index, to_index, richtext_types: ["Bold"|"Italic"]}`
  - Only present for long-form tweets with formatting applied

**Key differences:**

| Aspect        | Article (Draft.js)                                  | Tweet                                                  |
| ------------- | --------------------------------------------------- | ------------------------------------------------------ |
| Text source   | `content_state.blocks[].text`                       | `legacy.full_text` or `note_tweet.text`                |
| Block types   | 10+ types (headers, code, lists, quotes, atomic)    | Just text (single block equivalent)                    |
| Inline styles | `InlineStyleRanges` (BOLD, ITALIC, CODE, etc.)      | `richtext_tags` (Bold, Italic only) — long tweets only |
| Links         | Entity map with LINK type                           | `entities.urls[]` with indices                         |
| Images        | Entity map with MEDIA/IMAGE type + `media_entities` | `extended_entities.media[]`                            |
| Mentions      | Entity map with MENTION type                        | `entities.user_mentions[]` with indices                |
| Hashtags      | Entity map with HASHTAG type                        | `entities.hashtags[]` with indices                     |
| Structure     | Multi-block document                                | Single text blob per tweet                             |

---

### A5-Q4: Mapping tweets to the existing block model

**Resolved.** Each tweet maps to a small `model.Article`-like structure — not a full article, but a set of blocks and entities. The mapping is straightforward:

**Text → blocks:**

```
Tweet text → one "unstyled" block per paragraph (split on \n)
```

For long tweets, split `note_tweet.text` (or `legacy.full_text`) on newlines. Each line becomes an `unstyled` block. Empty lines become empty `unstyled` blocks (rendered as vertical space, same as articles).

**Entities → entity map + entity ranges:**

Tweet entities use `indices: [start, end]` which maps directly to `EntityRange{Offset: start, Length: end - start, Key: n}`.

| Tweet entity                | Maps to                   | Entity data                   |
| --------------------------- | ------------------------- | ----------------------------- |
| `urls[].expanded_url`       | `Entity{Type: "LINK"}`    | `{"url": expanded_url}`       |
| `user_mentions[]`           | `Entity{Type: "MENTION"}` | `{"screenName": screen_name}` |
| `hashtags[]`                | `Entity{Type: "HASHTAG"}` | `{"hashtag": text}`           |
| `extended_entities.media[]` | `Entity{Type: "MEDIA"}`   | `{"src": media_url_https}`    |

**Rich text tags → inline style ranges:**

```
richtext_tag{from_index, to_index, richtext_types: ["Bold"]}
→ InlineStyleRange{Offset: from_index, Length: to_index - from_index, Style: "BOLD"}
```

**Media → atomic blocks:**

Each media item in `extended_entities.media[]` becomes an `atomic` block with an entity range pointing to a MEDIA entity. Photos use `media_url_https`. Videos use the poster image (`media_url_https`) since PDFs can't embed video.

**Thread-level model — new struct needed:**

Rather than trying to force a thread into the existing `Article` struct, introduce a lightweight `Thread` type:

```go
// Thread represents an ordered collection of tweets forming a self-reply chain.
type Thread struct {
    ID        string      // conversation_id (root tweet ID)
    Author    string      // "Name (@screenname)"
    AvatarURL string      // Author's profile image URL
    Tweets    []Tweet     // Chronologically ordered
}

// Tweet represents a single tweet in a thread.
type Tweet struct {
    ID        string
    Text      string      // Full text (note_tweet.text or legacy.full_text)
    CreatedAt time.Time
    Blocks    []Block     // Parsed content blocks (reuses existing Block type)
    EntityMap map[string]Entity // Reuses existing Entity type
    Metrics   TweetMetrics      // Likes, retweets, replies, views
}

type TweetMetrics struct {
    Likes    int
    Retweets int
    Replies  int
    Views    int
}
```

**Why a new struct instead of reusing `Article`?**

- `Article` has fields that don't apply (Title, PreviewText, CoverImageURL, PublishedAt/ModifiedAt at article level)
- Threads have per-tweet metadata (timestamp, metrics) that doesn't fit the article model
- The rendering path is fundamentally different (cards vs prose)
- But `Block`, `Entity`, `InlineStyleRange`, `EntityRange` are reused as-is

**Converting Thread to Article for shared pipeline steps:**

For translation and validation, the thread can be flattened into an `Article`-compatible form:
- `Title` = first tweet's text (truncated to ~60 chars) or "Thread by @author"
- `Author` = thread author
- `Blocks` = all blocks from all tweets concatenated (with separator blocks between tweets)
- `EntityMap` = merged entity maps (with key offset to avoid collisions)

This allows `translate.TranslateArticle()` and `validate.ValidatePDF()` to work unchanged.

---

### A5-Q5: Thread-specific PDF layout (Typst)

**Resolved.** Card-based layout — each tweet rendered as a visual card with clear boundaries.

**Layout design:**

```
┌─────────────────────────────────────────────────┐
│  Thread by Author Name (@handle)                │
│  January 15, 2026 · 8 tweets                    │
│─────────────────────────────────────────────────│
│                                                 │
│  ┌─────────────────────────────────────────┐    │
│  │  @handle · 2:30 PM                  1/8 │    │
│  │                                         │    │
│  │  This is the first tweet in the thread. │    │
│  │  It sets up the topic.                  │    │
│  │                                         │    │
│  │  ♡ 142  ⟲ 23  💬 8  👁 1.2K            │    │
│  └─────────────────────────────────────────┘    │
│              │ (connector line)                 │
│  ┌─────────────────────────────────────────┐    │
│  │  @handle · 2:31 PM                  2/8 │    │
│  │                                         │    │
│  │  Here's the second tweet with an image. │    │
│  │                                         │    │
│  │  ┌─────────────────────────────────┐    │    │
│  │  │         [image]                 │    │    │
│  │  └─────────────────────────────────┘    │    │
│  │                                         │    │
│  │  ♡ 89  ⟲ 12  💬 3  👁 980               │    │
│  └─────────────────────────────────────────┘    │
│              │                                  │
│  ┌─────────────────────────────────────────┐    │
│  │  @handle · 2:32 PM                  3/8 │    │
│  │  ...                                    │    │
│  └─────────────────────────────────────────┘    │
│                                                 │
└─────────────────────────────────────────────────┘
```

**Typst implementation approach:**

```typst
// Thread header
#text(size: 20pt, weight: "bold")[Thread by Author Name]
#v(4pt)
#text(size: 10pt, fill: rgb("#555"))[@handle · January 15, 2026 · 8 tweets]
#v(8pt)
#line(length: 100%, stroke: 0.5pt + rgb("#ddd"))
#v(12pt)

// Per-tweet card
#block(
  width: 100%,
  inset: 16pt,
  radius: 8pt,
  stroke: 0.5pt + rgb("#ddd"),
)[
  // Card header: handle + timestamp + position
  #grid(
    columns: (1fr, auto),
    text(size: 10pt, weight: "bold")[\@handle · 2:30 PM],
    text(size: 9pt, fill: rgb("#555"))[1/8],
  )
  #v(8pt)

  // Tweet text (rendered using existing styled text renderer)
  This is the first tweet in the thread.

  #v(8pt)

  // Metrics row
  #text(size: 9pt, fill: rgb("#555"))[♡ 142  ⟲ 23  💬 8]
]

// Connector between cards
#v(-4pt)
#align(center)[#line(length: 0pt, start: (0pt, 0pt), end: (0pt, 16pt), stroke: 2pt + rgb("#ddd"))]
#v(-4pt)

// Next card...
```

**Dark mode:** Same approach as articles — card stroke becomes `rgb("#333")`, card background stays transparent (inherits page fill), text colors match existing dark mode palette.

**Key rendering decisions:**

- **No avatar images in V7.0:** Fetching and embedding profile pictures adds complexity (additional HTTP requests, cache management). Use `@handle` text badge instead. Can add avatars in a later iteration.
- **Metrics optional:** Show engagement counts if available, omit row if all zeros.
- **Connector lines** between cards create visual thread continuity.
- **Tweet numbering** (1/8, 2/8) helps readers track position in long threads.
- **Page breaks:** Typst handles this automatically — cards can split across pages. No need for manual break logic.

---

### A5-Q6: What about media in thread tweets?

**Resolved.**

- **Photos** (up to 4 per tweet): Download via `media_url_https`, base64-encode, render as `#figure()` inside the card. For multiple photos, use a 2-column grid layout.
- **Videos**: Use poster frame image (`media_url_https`), add a "▶ Video" overlay label. PDFs cannot embed video.
- **GIFs**: Use first frame (`media_url_https`), add a "GIF" label. Same limitation as video.
- **Reuse existing image pipeline:** `images.DownloadImages()` already handles URL → base64 conversion for entities with `Data["src"]`. The tweet parser just needs to populate `Entity.Data["src"]` from `media_url_https`.

---

### A5-Q7: What about quote tweets within threads?

**Deferred to V7.1.** Quote tweets add significant complexity:

- Need to fetch the quoted tweet's content (may be in the response already, or may need an extra API call)
- Need a nested card layout (card-within-card)
- Need to handle quoted tweets that are deleted or from suspended accounts

For V7.0: Render quote tweets as a link to the quoted tweet with a text indicator: "🔗 Quoting @user: [quoted tweet text preview]". This is simple, informative, and doesn't require nested rendering.

---

### A5-Q8: Query ID resolution for TweetDetail

**Resolved.** The `TweetDetail` query ID rotates on the same schedule as `TweetResultByRestId` (every 2-4 weeks) and is embedded in the same JS bundles.

The existing `extractQueryID()` function in `queryid.go` already accepts a `targetOperation` parameter:

```go
func extractQueryID(jsBody string, targetOperation string) (string, error)
```

To support `TweetDetail`, extend `ResolveQueryID` to accept the operation name, or add a parallel `ResolveThreadQueryID` that calls `extractQueryID(jsBody, "TweetDetail")`. The cache should store both query IDs (extend `queryIDCache` to hold multiple operation→ID mappings).

**Known recent query IDs (for hardcoded fallback):**

- `iFEr5AcP121Og4wx9Yqo3w` (gallery-dl, recent)
- `_8aYOgEDz35BrBcBal1-_w` (twscrape)
- `B9_KmbkLhXt6jRwGjJrweg` (gallery-dl dev)

---

## Pipeline Reuse Analysis

| Pipeline step          | Reusable?             | Notes                                                                                                                        |
| ---------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| URL detection          | **Extend**            | `ExtractArticleID` already accepts `/status/` URLs. Add a `DetectURLType(url) → "article" \| "thread"` function.             |
| Query ID resolution    | **Extend**            | Add `TweetDetail` operation support to `ResolveQueryID` or add `ResolveThreadQueryID`.                                       |
| API client             | **New function**      | `FetchThread(ctx, tweetID, queryID, cfg)` — same auth, different variables and response path.                                |
| Response parsing       | **New function**      | `ParseThread(data)` — parse `threaded_conversation_with_injections_v2` response, filter self-replies, map to `Thread` model. |
| Tweet → blocks         | **New function**      | `parseTweetToBlocks(tweet)` — map tweet text + entities + richtext_tags to `[]Block` + `map[string]Entity`.                  |
| Translation            | **Reuse**             | Flatten thread to Article-compatible form → `translate.TranslateArticle()` works unchanged.                                  |
| Image download         | **Reuse**             | `images.DownloadImages()` works on any Article with MEDIA entities in the entity map.                                        |
| HTML rendering         | **New template**      | Thread-specific HTML template with tweet cards.                                                                              |
| Typst rendering        | **New function**      | `renderTypstThread(thread, darkMode)` — card-based layout, reuses `renderTypstStyledText()` for tweet text.                  |
| PDF compilation        | **Reuse**             | `PrintToPDF()` just compiles Typst → PDF. Works unchanged.                                                                   |
| Validation             | **Reuse with tweaks** | `ValidatePDF()` works, but expected word count / title matching needs adjustment for thread structure.                       |
| Pipeline orchestration | **Extend**            | `pipeline.Run()` gains a branch: detect URL type → article path or thread path, then converge at render/validate.            |

**Estimated new code:**

| Component                | Estimated LOC | File                               |
| ------------------------ | ------------- | ---------------------------------- |
| `FetchThread()`          | ~60           | `internal/extract/client.go`       |
| Thread response types    | ~80           | `internal/extract/parse_thread.go` |
| `ParseThread()`          | ~120          | `internal/extract/parse_thread.go` |
| `parseTweetToBlocks()`   | ~80           | `internal/extract/parse_thread.go` |
| `Thread` / `Tweet` model | ~40           | `internal/model/thread.go`         |
| `renderTypstThread()`    | ~150          | `internal/render/typst_thread.go`  |
| Thread HTML template     | ~100          | `internal/render/html_thread.go`   |
| Pipeline thread branch   | ~40           | `internal/pipeline/pipeline.go`    |
| URL type detection       | ~20           | `internal/extract/article_id.go`   |
| Query ID extension       | ~30           | `internal/extract/queryid.go`      |
| **Total**                | **~720**      |                                    |

---

## Acceptance Criteria Check

| Criterion                                                                                | Status                                                                                                                                                      |
| ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The specific API endpoint(s) to fetch a complete thread                                  | ✅ `TweetDetail` GraphQL endpoint, same auth                                                                                                                |
| The response format and how to identify all tweets in the chain                          | ✅ `threaded_conversation_with_injections_v2`, filter `tweet-*` entries by same author + conversation_id                                                    |
| A mapping from tweet entities to the existing block model (or why a new model is needed) | ✅ New `Thread`/`Tweet` structs, but `Block`/`Entity`/`InlineStyleRange`/`EntityRange` reused. Tweet text/entities/richtext_tags map cleanly.               |
| A concrete Typst layout for thread PDFs                                                  | ✅ Card-based layout with header, per-tweet cards (stroke border, handle+timestamp, content, metrics), connector lines. Dark mode supported.                |
| What can reuse the existing pipeline and what needs new code                             | ✅ Translation, image download, PDF compilation, validation reused. New: fetch, parse, tweet→blocks, Typst thread template, HTML thread template. ~720 LOC. |

**Spike status: ✅ Complete.** All unknowns (A5b, A5c, A5d) are resolved. V7 implementation can proceed.

---

## Implementation Slicing (Recommended)

If V7 is picked up, slice it into three sub-deliverables:

1. **V7a: Fetch + parse thread** — `FetchThread()`, `ParseThread()`, `parseTweetToBlocks()`, `Thread`/`Tweet` model. Demo: run with thread URL → print thread summary (tweet count, author, text preview).
2. **V7b: Render thread PDF** — `renderTypstThread()`, thread HTML template, pipeline thread branch. Demo: run with thread URL → get PDF with card layout.
3. **V7c: Polish + integration** — URL type auto-detection, MCP + HTTP API support for threads, validation tuning, quote tweet preview links. Demo: all three interfaces handle thread URLs seamlessly.

---

## References

- [gallery-dl twitter.py](https://github.com/mikf/gallery-dl/blob/master/gallery_dl/extractor/twitter.py) — TweetDetail endpoint usage, self-reply filtering, response parsing
- [twscrape](https://github.com/vladkens/twscrape) — `tweet_details()` method, GQL_FEATURES dictionary
- [yt-dlp twitter.py](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/twitter.py) — TweetResultByRestId usage, `_graphql_to_legacy` normalization
- [API Design of X Home Timeline (Trekhleb)](https://trekhleb.dev/blog/2024/api-design-x-home-timeline/) — full TypeScript type definitions for timeline/tweet responses
- [Trekhleb TypeScript types](https://github.com/trekhleb/trekhleb.github.io/blob/master/src/posts/2024/api-design-x-home-timeline/types/x.ts) — `TimelineItem`, `TimelineModule`, `TimelineTweet`, `Tweet` types
- [nitter GraphQL client](https://github.com/zedeus/nitter) — `getTweet()` returning `Conversation` with ancestors + replies
- [twitter-api-client](https://github.com/trevorhobenshield/twitter-api-client) — Python implementation of all X GraphQL endpoints
- [X Developer Docs — Tweet object](https://developer.twitter.com/en/docs/twitter-api/data-dictionary/object-model/tweet) — entities, extended_entities, note_tweet fields
