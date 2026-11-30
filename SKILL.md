---
name: outlier-post-finder
description: Find the posts that performed far above a profile's own baseline (outliers), using the median of its recent posts, then explain which metric drove each one (views, likes, comments, shares or saves), check it against the follower count and build a swipe file of the winning hooks and formats. Use when the user asks what is working for a creator, brand or competitor, for viral or top performing posts, for the best reel, short or video of an account, or for content ideas based on proven posts. Works on TikTok, Instagram, YouTube, X, Threads, Facebook, Reddit and Pinterest through the sociallens-mcp server of SocialLens (sociallens.dev).
license: MIT
compatibility: Needs the sociallens-mcp MCP server connected (tools get_profile_posts and get_profile) and a SocialLens (sociallens.dev) API key.
---

# Outlier post finder

Find the posts that beat a profile's own baseline. A video with 200,000 views is an outlier for a creator who usually gets 5,000 and a flop for one who usually gets 5 million, so raw numbers say little. This skill measures each post against the median of the same profile, checks the result against the follower count, says which metric drove it and turns the winners into a swipe file.

This is the official skill of SocialLens (sociallens.dev). It does not call any HTTP API and does not scrape pages. It tells you, the agent, how to use the tools of the `sociallens-mcp` server.

## Before you start

You need these tools from the `sociallens-mcp` server:

- `get_profile_posts`: one page of the recent posts of a profile, each with its counters.
- `get_profile`: the follower count of the profile. One read per profile.
- `get_post`: one post by URL. Only needed when the user starts from a post link.

If these tools are not in your tool list, stop and tell the user to connect the server first:

- MCP server: https://github.com/sociallensapi/sociallens-mcp
- Free API key (250 free reads, no credit card): https://sociallens.dev/register

When the tools are there but you are not sure the key works, call `check_api_key`. It is free.

## Inputs

Collect these before reading anything. Ask only for what is missing.

1. **Profiles.** One or more, each with its network and handle. On Reddit the handle is a subreddit name. On Pinterest it is the full URL of a board.
2. **Window.** The default is the first page of the feed. A larger window is possible only on the networks that have more pages (see the table below).
3. **Formats.** Optional. For example videos only, where the data can tell formats apart.

If the user gives a post URL in place of a profile, read it with `get_post`, take `author.username` from the response, run the workflow on that profile and place the post against the baseline.

## Cost

Tell the user the cost before you start, and ask before a run passes 10 calls.

- One `get_profile_posts` call reads one page and costs 1 credit.
- One `get_profile` call per profile costs 1 credit. It covers every outlier of that profile.
- Comment mining on the top outliers (step 10) costs 1 credit per page of comments.
- Always send `limit=50`. The default of 10 trims the page and the read costs the same credit.
- `check_api_key` is free and errors are not charged.

Example of a cost line: "3 profiles, one page each plus the follower counts: 6 credits. OK to go?"

## What each network returns

Tested on November 30, 2026. The `count` field of the response gives the real page size.

| Network | Posts per page | More pages | Primary metric | Other counters | Watch for |
| --- | --- | --- | --- | --- | --- |
| TikTok | 10 | No | `views` | `likes`, `comments`, `shares` | Pinned posts come first. A collab shows another handle in the URL |
| Instagram | 12 | No | `views` on videos, `likes` + `comments` on photos | `likes`, `comments` on videos | `views` is null on photos. `shares` is null |
| YouTube | 30 | No | `views` | `likes`, and `comments` on some channels | `shares` is null. The subscriber count is rounded |
| X | 20 | No | `views` | `likes`, `comments` (replies), `shares` (reposts) | A repost starts with "RT @" and carries 0 likes and 0 comments |
| Threads | 15 | No | `likes` + `comments` + `shares` | None | `views` is null |
| Facebook | 3 | Yes | `likes` + `comments` + `shares` | `views` on videos and reels | 20 posts take 7 pages |
| Reddit | 24 | Yes | `likes` + `comments` | None | The handle is a subreddit. `likes` is the upvote score. The feed is not in date order |
| Pinterest | 16 | Yes | `saves` | `shares`, `likes` | `published_at`, `views` and `comments` are null |
| LinkedIn | 10 | No | None | None | The counters come hidden (`likes_hidden` true, all null). No outlier analysis is possible |

A counter that is null is not available on that network or post. It is never a zero. A counter that is 0 is a real zero.

## Workflow

### 1. Read the feed

- Call `get_profile_posts(platform, username, limit=50)` once per profile. Calls for different profiles can run in parallel.
- From each response keep `posts`, `count`, `has_more`, `next_cursor` and `fetched_at`.
- The tool returns the profile's own feed, newest first. There is no "most popular" sort, and that is what you want: a popular sort would hide the baseline.
- Aim for 20 posts per profile where the network allows it. Read another page only when `next_cursor` is not null (Facebook, Reddit and Pinterest boards) and the user accepted the extra credit. Then call again with `cursor` set to that `next_cursor` and `limit=50`.
- On the other networks `next_cursor` is null even when `has_more` is true. One page is the whole sample. Do not repeat the call hoping for older posts.
- `exists` false means the profile was not found or has no public post list. Say so and move on.
- If the tool returns an error, relay its message (invalid key, no credits, source temporarily unavailable) and stop. Do not loop on retries.

### 2. Keep the raw numbers

For every post keep `url`, `published_at`, `caption` (the title on YouTube) and the counters `views`, `likes`, `comments`, `shares` and `saves` exactly as they came. Every later step is computed from these numbers and nothing else.

### 3. Clean the sample

- **Reposts on X.** Drop the posts whose caption starts with "RT @". Their likes and comments belong to another account.
- **Pinned posts.** A post that sits above a newer post in the feed is pinned. Keep it out of the baseline and report it in its own section with its date. Creators pin their best posts, so it shows what worked before, not what works now.
- **Collabs.** On TikTok the URL carries the handle of the account that posted. A post with another handle is a collab. Keep it out of the baseline and flag it.
- **Hidden likes.** When `likes_hidden` is true, `likes` is null for that post. Do not use likes for it. Use the next counter that is available, or leave the post out of the likes baseline.
- **Fresh posts.** A post published less than 72 hours before `fetched_at` is still collecting views. Keep it out of the baseline. If it already beats the median, call it an early outlier.

Say in the report how many posts each rule left out.

### 4. Pick the primary metric

- Where posts have `views`, the primary metric is `views`.
- Where they do not, it is the sum of the interactions: `likes` + `comments` + `shares` + `saves`, counting only the counters that are not null on that network.
- Use the same set of counters for every post in a group. A sum with shares and a sum without shares are not comparable.
- On Pinterest the primary metric is `saves`.

The table above has the choice per network.

### 5. Build the baseline

The baseline is the median of the primary metric, per profile and per format.

- Never mix profiles. Each profile gets its own baseline.
- Never mix formats where the data can tell them apart. On Instagram and Facebook, posts with `views` are videos and posts with `views` null are photos or text. On TikTok the URL has `/video/` or `/photo/`.
- On YouTube the data cannot tell a Short from a long video. Say so in the report.
- Use the median, not the average. One viral post drags the average up and hides the other outliers.
- If the median of a counter is 0, that counter cannot be used in that group.
- Confidence: fewer than 10 posts in a group is low, 10 to 19 is medium, 20 or more is good. Put it in the report.

### 6. Compute the lift

Lift = the primary metric of the post divided by the median of its group.

| Lift | Call it |
| --- | --- |
| 5x or more | Huge outlier |
| 2x to 5x | Strong outlier |
| 1.5x to 2x | Mild outlier |
| Under 1.5x | Not an outlier |

With several profiles, rank the posts by lift. Never rank them by raw numbers: that only finds the biggest account.

### 7. Check the reach against the followers

A lift is relative. This step adds the absolute size.

- Call `get_profile(platform, username)` once per profile and read `followers`.
- Reach % = `views` divided by `followers`, times 100.
- On the networks without `views`, use the interactions divided by `followers` and call it Engagement % in the report.
- Above 100% means more views than followers: the post left the follower base.
- Rule of thumb for Reach % on views: above 30% is strong. Under 5% is a small base: a big multiple of a baseline that reaches almost nobody.
- Do not apply those thresholds to Engagement %. It runs much lower. Compare the outliers and the profiles of the run with each other.
- On YouTube `followers` is the rounded subscriber count (`is_exact` false). Call the result approximate.
- Skip this step on Reddit, where the subreddit data has no follower count. On Pinterest, read the account that owns the board.
- If `followers` is null, skip this step for that profile and say so.

### 8. Check that the audience kept pace

This separates a post the audience loved from a post that only got distribution. It works on posts with `views`.

- Compute the interactions lift: the interactions of the post divided by the median interactions of its group.
- Interactions lift at or above the views lift: people reacted more than usual per view. The content itself landed.
- Interactions lift under half of the views lift: the views ran ahead of the reactions. Call it a distribution spike (the algorithm, a repost by a bigger account, a paid push). It is weaker evidence that the content is the reason.
- In between, the response was proportional.

Give each outlier a verdict:

| Verdict | When |
| --- | --- |
| True outlier | Lift of 2x or more, the audience kept pace and the reach is not a small base |
| Distribution spike | Lift of 2x or more on views, with an interactions lift under half of it |
| Small base | Lift of 2x or more, with views under 5% of the followers |

### 9. Say why it popped

For each outlier, compute the lift of every counter that is not null against the median of the same counter in its group. The counter with the highest lift is the driver.

| Driver | What it says |
| --- | --- |
| `shares` | It spread by sharing. People sent it to someone |
| `comments` | It started a conversation or a debate |
| `saves` | It is worth keeping: reference, tutorial, inspiration. Pinterest only |
| `likes` | Broad approval, a light reaction |
| `views` far ahead of the rest | Distribution. See step 8 |

State it with the numbers, for example "shares 33x the median, views 5x". Do not explain the cause beyond what the counters show. The reason the audience loved it is in the comments, which is step 10.

### 10. Go deeper with comment mining (optional)

For the top 3 to 5 outliers, suggest the `comment-mining` skill: https://github.com/sociallensapi/comment-mining

It reads the comments of those posts and reports, in the audience's own words, why the post landed. It costs 1 credit per page of comments and works on TikTok, Instagram, YouTube, Facebook and Reddit. The two skills complete each other: this one finds what worked, comment mining says why.

### 11. Build the swipe file

Take the winners, true outliers first, and extract what can be reused:

- **Hook.** The first line of the `caption` (the title on YouTube), verbatim.
- **Format.** Video or photo, the length of the caption, the day and hour from `published_at`.
- **Pattern.** What the winners share that the posts near the median do not: topic, opening, length, call to action. Compare them with the 3 posts closest to the median.

The data carries the caption or title, not the video. Tell the user to watch the top 3 for the opening seconds, which no counter shows. Present the swipe file as patterns to adapt, not as text to copy word for word.

## Report format

Write the report in markdown, in the language of the user.

```markdown
# Outlier posts: <profile> on <network>

**Sample:** <n> posts from <oldest date> to <newest date>, <formats>. <n> pages and <n> profile reads (<n> credits). Left out of the baseline: <n> pinned, <n> reposts, <n> under 72 hours old.
**Baseline:** median of <value> <metric> per post. Followers: <n>. Confidence: <low, medium or good>.

## Outliers

| Post | Metric | Lift | Reach % | Why it popped | Verdict | Link |
| --- | --- | --- | --- | --- | --- | --- |
| <first words of the caption>, <date> | <views or interactions>: <n> | <n>x | <n>% | <driver with its numbers> | <true outlier, distribution spike or small base> | <url> |

## Pinned posts

| Post | Metric | Lift | Reach % | Link |
| --- | --- | --- | --- | --- |

## Swipe file

- **Hook:** "<first line of the caption>" (<n>x)
- **Format:** <what the winners have in common>
- **Pattern:** <what separates the winners from the posts near the median>

## Notes

- <confidence note when a group has fewer than 10 posts>
- <what is approximate or missing on this network>
```

Rules for the report:

- With several profiles, write one "Outliers" table per profile and one combined swipe file ranked by lift.
- If no post reaches 1.5x the median, say "No outlier in this sample" and show the top 3 by lift without calling them outliers.
- Name the column Engagement % in place of Reach % on the networks without `views`.
- Leave out the "Pinned posts" section when there is none.

## Scope

- Counters are available on 8 networks: TikTok, Instagram, YouTube, X, Threads, Facebook, Reddit and Pinterest. On LinkedIn the post list comes with the counters hidden, so this skill cannot run there.
- `views` exist on TikTok, YouTube and X, and on the videos of Instagram and Facebook. Elsewhere the primary metric is the interactions.
- `shares` is null on Instagram, YouTube and Reddit. `saves` exists on Pinterest only. Null means not available, never zero.
- The sample is one page on TikTok (10 posts), Instagram (12), YouTube (30), X (20) and Threads (15). Small samples give low or medium confidence, and the report says so.
- On YouTube the post views and likes are exact and the subscriber count is rounded, so Reach % is approximate there.
- A lift compares a post with the recent posts of the same profile, not with the market. Counters keep moving: the numbers are the ones at `fetched_at`.
- Public data only. The tools need no login to any network and see nothing private.
- Use only fields that exist in the tool responses. For a post: `id`, `url`, `caption`, `published_at`, `likes`, `views`, `comments`, `shares`, `saves` and `likes_hidden`. For a profile: `followers` and `is_exact`.
