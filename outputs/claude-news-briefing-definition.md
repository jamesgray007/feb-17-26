# Workflow Definition: Claude News Briefing

## Metadata

| Field | Value |
|-------|-------|
| **Workflow** | Claude News Briefing |
| **Description** | Research and compile the latest Claude Code, Anthropic, and Claude Cowork news into a curated, linked markdown briefing |
| **Outcome** | A saved markdown file with 5-10 top stories and links from the last 3 days |
| **Trigger** | On-demand via `/claude-news-briefing` command |
| **Type** | Research & Curation |
| **Pattern** | Skill-powered prompt |
| **Owner** | James Gray |

## Refined Steps

### Step 1: Search official sources
- **Action:** Run site-specific web searches for claude.ai, anthropic.com, claude.com/blog
- **Input:** Search queries scoped to last 3 days
- **Output:** Raw results (titles, URLs, snippets)
- **Failure mode:** No results → proceed to next sub-step

### Step 1b: Search X/Twitter
- **Action:** Search for posts from @AnthropicAI, @alexalbert__
- **Input:** Search queries scoped to last 3 days
- **Output:** Raw results

### Step 1c: Search general web / tech media
- **Action:** Search TechCrunch, The Verge, Ars Technica, and general web for Claude/Anthropic coverage
- **Input:** Search queries scoped to last 3 days
- **Output:** Raw results

### Step 1d: Search YouTube
- **Action:** Search for recent Claude/Anthropic video content from priority channels
- **Input:** Search queries scoped to last 3 days
- **Output:** Raw results

### Step 1e: Fallback — expand time window
- **Decision point:** If total results across 1a-1d yield fewer than 5 quality items
- **Action:** Re-run searches with 7-day window
- **Output:** Additional raw results

### Step 2a: Deduplicate
- **Action:** Consolidate stories covered by 3+ sources into single items, keeping the best/most authoritative source
- **Input:** All raw results from Step 1
- **Output:** Deduplicated list

### Step 2b: Rank by tier
- **Action:** Apply 3-tier ranking system:
  - **Tier 1** (always include): Product launches, major announcements, partnerships
  - **Tier 2** (include if quality): Tutorials, documentation updates, high-quality reviews
  - **Tier 3** (include if space): General coverage, commentary, community discussion
- **Input:** Deduplicated list
- **Output:** Ranked, filtered list (target 5-10 items)

### Step 2c: Format
- **Action:** Format each item as: `**[Title]** — [One-line summary]. [Source link]. ([date])`
- **Input:** Ranked list
- **Output:** Formatted bulleted list grouped by category

### Step 3: Save to file
- **Action:** Write formatted briefing to `outputs/claude-news-YYYY-MM-DD.md`
- **Decision point:** Create `outputs/` directory if it doesn't exist
- **Input:** Formatted bulleted list
- **Output:** Saved markdown file

## Step Sequence

```
1a → 1b → 1c → 1d → [1e if <5 items] → 2a → 2b → 2c → 3
```

All Step 1 sub-steps are sequential (WebSearch calls). Steps 2-3 are sequential and depend on Step 1 completion.

## Context Shopping List

| Artifact | Used By | Status | Key Contents |
|----------|---------|--------|--------------|
| Source list | Step 1 | Built into skill | Official URLs, X accounts, YouTube channels |
| Tier ranking rules | Step 2b | Built into skill | 3-tier classification criteria |
| Output template | Step 3 | Built into skill | Markdown format with sections |
| Date range logic | Steps 1, 1e | Built into skill | 3-day default, 7-day fallback |

## Implementation

**Pattern:** Skill-powered prompt
**Skill location:** `~/.claude/skills/claude-news-briefing/SKILL.md`
**Invocation:** `/claude-news-briefing`
