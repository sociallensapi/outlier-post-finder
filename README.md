# outlier-post-finder

Agent skill that finds the posts that beat a profile's own baseline, says which metric drove each one and checks it against the follower count.

Official skill of SocialLens (sociallens.dev). Get a free API key (250 free reads, no credit card): https://sociallens.dev/register

It runs on top of the official MCP server: https://github.com/sociallensapi/sociallens-mcp

## What it does

A video with 200,000 views is an outlier for a creator who usually gets 5,000 and a flop for one who usually gets 5 million. Give your AI agent one or more profiles and the skill tells it how to:

- read the recent posts with the `get_profile_posts` tool
- build the baseline as the median of the same profile, per format, never mixing accounts
- compute the lift of every post against that baseline and rank the outliers
- read the follower count with `get_profile` and show the reach of each outlier as a share of the followers. A big multiple of a tiny baseline is not the same as a post that reached half the audience
- say which counter drove the outlier (views, likes, comments, shares or saves), from the real numbers
- tell a post the audience loved from one that only got distribution, by checking whether the reactions kept pace with the views
- turn the winners into a swipe file of hooks, formats and patterns

Networks: TikTok, Instagram, YouTube, X, Threads, Facebook, Reddit and Pinterest.

## Example

Real run on the public NASA account on TikTok, November 30, 2026.

Baseline: median of 191,730 views over 8 posts (1 pinned post and 1 collab left out), 2,262,486 followers, low confidence (fewer than 10 posts).

| Post | Metric | Lift | Reach % | Why it popped | Verdict |
| --- | --- | --- | --- | --- | --- |
| "Special delivery: the Moon.", Nov 7 | views: 1,096,498 | 5.7x | 48.5% | shares 26x the median, comments 16x, likes 16x | True outlier |

The pinned post ("Something big just landed on TikTok.", Jul 21) had 1,851,725 views, 9.7x the baseline. It is reported apart because a pinned post shows what worked before.

## Install

1. Install and connect the MCP server. The steps for Claude Code, Cursor and other clients are in its README: https://github.com/sociallensapi/sociallens-mcp
2. Copy this folder into the skills folder of your agent. The folder must be named `outlier-post-finder` and hold the `SKILL.md` file.

| Agent | All your projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/outlier-post-finder/` | `.claude/skills/outlier-post-finder/` |
| Cursor | `~/.cursor/skills/outlier-post-finder/` | `.cursor/skills/outlier-post-finder/` |
| Codex | `~/.agents/skills/outlier-post-finder/` | `.agents/skills/outlier-post-finder/` |

Any other agent that reads `SKILL.md` files works the same way: put the folder where that agent looks for skills.

The API key stays in the config of the MCP server, in the `SOCIALLENS_API_KEY` environment variable. This skill holds no key and makes no HTTP call.

## Use

Ask your agent in plain language:

- "Find the outlier posts of nasa on TikTok."
- "What is working for these 3 competitors on YouTube? Build me a swipe file."
- "Is this video an outlier for its creator? POST_URL"

## What you get

A markdown report with:

- the sample and the baseline: how many posts, the dates, the median, the follower count and the confidence
- **Outliers**: a table with the metric, the lift, the reach as a share of the followers, why it popped and a verdict (true outlier, distribution spike or small base)
- **Pinned posts**, reported apart
- **Swipe file**: the hooks, formats and patterns of the winners

## Cost

- 1 credit per page of posts and 1 credit per profile for the follower count. One profile is usually 2 credits.
- Facebook returns 3 posts per page, so a 20 post sample there takes 7 pages. The agent tells you the cost before it runs.
- A new account starts with 250 free reads.

## Scope

- The sample is one page of recent posts on TikTok (10 posts), Instagram (12), YouTube (30), X (20) and Threads (15). Facebook, Reddit and Pinterest boards have more pages.
- Views exist on TikTok, YouTube and X, and on the videos of Instagram and Facebook. Elsewhere the skill ranks by interactions.
- Shares are not available on Instagram, YouTube and Reddit. Saves exist on Pinterest only.
- LinkedIn is not supported: the post list comes with the counters hidden.
- YouTube publishes rounded subscriber counts, so the reach is approximate there.
- Public data only. No login to any social network.

## Works with comment-mining

This skill finds what worked. To learn why the audience loved it, run the comment-mining skill on the top outliers: https://github.com/sociallensapi/comment-mining

## Links

- MCP server: https://github.com/sociallensapi/sociallens-mcp
Full guide: https://sociallens.dev/blog/find-viral-posts-any-creator-outlier-posts
- Setup guide for the MCP server: https://sociallens.dev/blog/social-media-mcp-server-ai-agent-data
- More guides: https://sociallens.dev/blog

## License

MIT. See the LICENSE file.
