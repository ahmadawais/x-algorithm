# 🚀 Maximizing Your Reach on X: An Algorithm Deep Dive

> **TL;DR**: The X "For You" feed uses a Grok-based AI transformer that predicts engagement probabilities. Your post's score is a weighted sum of predicted actions. Focus on generating **likes, reposts, replies, video quality views, shares, and profile clicks** while avoiding **blocks, mutes, reports, and "not interested"** signals.

---

## Table of Contents

1. [How the Algorithm Works](#how-the-algorithm-works)
2. [The Scoring Formula](#the-scoring-formula)
3. [Engagement Weights Analysis](#engagement-weights-analysis)
4. [Actionable Strategies for Maximum Reach](#actionable-strategies-for-maximum-reach)
5. [What Gets You Filtered Out](#what-gets-you-filtered-out)
6. [The Two-Tower Retrieval System](#the-two-tower-retrieval-system)
7. [Author Diversity Penalty](#author-diversity-penalty)
8. [In-Network vs Out-of-Network](#in-network-vs-out-of-network)
9. [Key Takeaways](#key-takeaways)

---

## How the Algorithm Works

The X "For You" feed runs through a sophisticated pipeline:

```
User Request → Home Mixer → Candidate Sourcing → Scoring → Ranking → Feed
```

### Pipeline Stages

1. **Candidate Sourcing**: Posts come from two sources:
   - **Thunder (In-Network)**: Recent posts from accounts you follow
   - **Phoenix Retrieval (Out-of-Network)**: ML-discovered posts from the global corpus

2. **Hydration**: Posts are enriched with metadata (author info, video duration, subscription status)

3. **Filtering**: Ineligible posts are removed (duplicates, old content, blocked authors, muted keywords)

4. **Scoring**: Each post gets scored by the **Phoenix Grok-based transformer** predicting engagement probabilities

5. **Weighted Combination**: Predicted probabilities are combined using weights

6. **Author Diversity**: Repeated posts from the same author get attenuated

7. **Selection**: Top K posts are selected by final score

---

## The Scoring Formula

The heart of the algorithm is the **Weighted Scorer** that combines multiple engagement predictions:

```
Final Score = Σ (weight_i × P(action_i)) + offset
```

The Phoenix model predicts probabilities for these actions:

| Action | Type | Impact |
|--------|------|--------|
| `favorite_score` (Like) | Positive | ⬆️ High boost |
| `reply_score` | Positive | ⬆️ Medium boost |
| `retweet_score` | Positive | ⬆️ High boost |
| `quote_score` | Positive | ⬆️ Medium boost |
| `click_score` | Positive | ⬆️ Boost |
| `profile_click_score` | Positive | ⬆️ Boost |
| `photo_expand_score` | Positive | ⬆️ Boost |
| `vqv_score` (Video Quality View) | Positive | ⬆️ High boost (video only) |
| `share_score` | Positive | ⬆️ High boost |
| `share_via_dm_score` | Positive | ⬆️ High boost |
| `share_via_copy_link_score` | Positive | ⬆️ Boost |
| `dwell_score` | Positive | ⬆️ Boost |
| `dwell_time` (continuous) | Positive | ⬆️ Boost |
| `follow_author_score` | Positive | ⬆️ High boost |
| `quoted_click_score` | Positive | ⬆️ Boost |
| `not_interested_score` | **Negative** | ⬇️ Penalty |
| `block_author_score` | **Negative** | ⬇️ Major penalty |
| `mute_author_score` | **Negative** | ⬇️ Major penalty |
| `report_score` | **Negative** | ⬇️ Major penalty |

---

## Engagement Weights Analysis

Based on the algorithm structure, here's the hierarchy of what matters most:

### 🏆 Highest Impact Actions

1. **Likes (Favorites)** - The most fundamental engagement signal
2. **Reposts** - Indicates content worth sharing to followers
3. **Video Quality Views** - For videos longer than the minimum duration threshold
4. **Shares (DM/Copy Link)** - Strong signal of valuable content
5. **Follow Author** - Indicates compelling authorship

### 📈 Medium Impact Actions

6. **Replies** - Shows conversation-worthy content
7. **Quotes** - Content worth commenting on publicly
8. **Profile Clicks** - Author curiosity signal
9. **Dwell Time** - Time spent reading/viewing the post

### ⚠️ Negative Impact (Avoid These!)

10. **"Not Interested"** - Direct negative feedback
11. **Block Author** - Major trust penalty
12. **Mute Author** - Content quality signal
13. **Report** - Content violation signal

---

## Actionable Strategies for Maximum Reach

### 1. 🎯 Optimize for Engagement Triggers

**Write hooks that encourage:**
- Likes → Strong opinions, relatable content, humor
- Replies → Ask questions, be controversial (carefully), leave open loops
- Reposts → Provide value others want to share (tips, insights, breaking news)
- Profile clicks → Be intriguing, have a memorable personality

### 2. 📹 Video Content Strategy

The algorithm uses **Video Quality View (VQV)** scoring, but ONLY for videos exceeding a minimum duration:

```rust
fn vqv_weight_eligibility(candidate: &PostCandidate) -> f64 {
    // Check if video exists AND exceeds minimum duration threshold
    if candidate.video_duration_ms.is_some_and(|ms| ms > p::MIN_VIDEO_DURATION_MS) {
        p::VQV_WEIGHT
    } else {
        0.0
    }
}
```

**Key insight**: Short clips may not get the VQV boost. Make videos substantial enough to count for quality view scoring.

### 3. 🕐 Post Timing & Freshness

The `AgeFilter` removes posts older than a threshold:

```rust
fn is_within_age(&self, tweet_id: i64) -> bool {
    snowflake::duration_since_creation_opt(tweet_id)
        .map(|age| age <= self.max_age)
        .unwrap_or(false)
}
```

**Strategy**: Post consistently to stay in the candidate pool. Old posts are filtered out before scoring even happens.

### 4. 📊 Dwell Time Optimization

The algorithm tracks both binary dwell (`dwell_score`) and continuous dwell time (`dwell_time`):

**Tips to increase dwell:**
- Use line breaks for scanability
- Create thread hooks that keep people reading
- Use images/media that require time to process
- Write compelling first lines that pull readers in

### 5. 🔗 Share-Optimized Content

Three separate share signals are tracked:
- `share_score` - General sharing
- `share_via_dm_score` - DM sharing
- `share_via_copy_link_score` - Link copying

**Content that gets shared:**
- Useful tips and tutorials
- Breaking news with unique insight
- Controversial takes (be careful!)
- Entertaining content people want to show others

### 6. 🚫 Avoid Negative Signals

The algorithm applies **negative weights** to:
- Not interested clicks
- Author blocks
- Author mutes
- Reports

**What triggers these:**
- Spammy content
- Overly promotional posts
- Offensive material
- Engagement bait that disappoints

---

## What Gets You Filtered Out

Before scoring even happens, these filters can remove your content:

| Filter | What It Removes |
|--------|-----------------|
| `DropDuplicatesFilter` | Duplicate post IDs |
| `AgeFilter` | Posts older than threshold |
| `SelfpostFilter` | User's own posts (from their feed) |
| `RepostDeduplicationFilter` | Duplicate reposts of same content |
| `PreviouslySeenPostsFilter` | Posts user has already seen |
| `PreviouslyServedPostsFilter` | Posts already served in session |
| `MutedKeywordFilter` | Posts with user's muted keywords |
| `AuthorSocialgraphFilter` | Posts from blocked/muted authors |
| `VFFilter` | Deleted/spam/violence/gore content (Visibility Filtering) |
| `DedupConversationFilter` | Duplicate conversation branches |

### Avoiding Filter Removal

1. **Don't repeat yourself** - Unique content wins
2. **Stay within guidelines** - Avoid VF filter triggers
3. **Know your audience's muted keywords** - Don't trigger mute lists
4. **Post fresh content** - Age filtering is real

---

## The Two-Tower Retrieval System

For **out-of-network** (OON) discovery, Phoenix uses a **two-tower model**:

```
┌──────────────┐      ┌───────────────────┐
│  User Tower  │      │  Candidate Tower  │
│              │      │                   │
│ Encodes:     │      │ Encodes all posts │
│ - History    │      │ into embeddings   │
│ - Features   │      │                   │
│ - Engagement │      │                   │
└──────┬───────┘      └─────────┬─────────┘
       │                        │
       ▼                        ▼
   User Embedding          Post Embeddings
       │                        │
       └────────────┬───────────┘
                    │
            Dot Product Similarity
                    │
                    ▼
         Top-K Retrieved Candidates
```

### How to Get Retrieved Out-of-Network

Your post embedding must be **similar** to user embeddings of people who might engage with it. This is influenced by:

1. **Your historical engagement patterns** - What your engaged audience looks like
2. **Content similarity** - Topics, style, format
3. **Author reputation** - Your cumulative engagement history

---

## Author Diversity Penalty

The `AuthorDiversityScorer` attenuates repeated posts from the same author:

```rust
fn multiplier(&self, position: usize) -> f64 {
    (1.0 - self.floor) * self.decay_factor.powf(position as f64) + self.floor
}
```

**What this means:**
- Your 1st post in someone's feed gets full score
- Your 2nd post gets decay_factor × score
- Your 3rd post gets decay_factor² × score
- This continues until hitting a floor

**Strategy**: Quality over quantity. One viral post is better than five mid posts in terms of feed real estate.

---

## In-Network vs Out-of-Network

The algorithm treats in-network (followers) and out-of-network (discovery) differently:

```rust
// OON Scorer applies a weight factor to out-of-network content
let updated_score = c.score.map(|base_score| match c.in_network {
    Some(false) => base_score * p::OON_WEIGHT_FACTOR,
    _ => base_score,
});
```

### In-Network Advantages

- Content from followed accounts gets served via **Thunder** (fast, in-memory)
- No retrieval competition - directly sourced
- Higher baseline trust

### Out-of-Network (OON) Path

- Must be retrieved via Phoenix ML similarity search
- Competes with global corpus
- Gets multiplied by `OON_WEIGHT_FACTOR` (can be boost or penalty)

**Strategy**: Build a strong follower base for in-network reach, but create highly engaging content to break into OON discovery.

---

## Key Takeaways

### ✅ DO:

1. **Create content that gets liked and reposted** - Highest positive weights
2. **Encourage replies** - Opens conversation threads
3. **Make shareable content** - Multiple share signals matter
4. **Post videos of substantial length** - VQV scoring applies
5. **Optimize for dwell time** - Write compelling, readable content
6. **Be consistent but not spammy** - Author diversity penalty is real
7. **Build followers** - In-network has advantages
8. **Create content that makes people follow you** - High engagement signal

### ❌ DON'T:

1. **Trigger "Not Interested"** - Direct negative signal
2. **Get blocked or muted** - Major penalties
3. **Get reported** - Content quality signal
4. **Post identical content repeatedly** - Dedup filters
5. **Use commonly muted keywords** - Filter removal
6. **Post stale content** - Age filter applies
7. **Spam multiple posts** - Author diversity penalty

### 🎯 The Ultimate Formula

```
Maximize: P(like) + P(repost) + P(share) + P(reply) + P(VQV) + P(follow)
Minimize: P(block) + P(mute) + P(report) + P(not_interested)
```

The algorithm doesn't care about vanity metrics or follower counts directly. It cares about **predicted engagement** for the specific user seeing your content.

**Create content that people genuinely want to engage with, and the algorithm will reward you.**

---

## Technical Reference

This analysis is based on the open-source X recommendation algorithm:

- **Home Mixer**: Orchestration layer (`home-mixer/`)
- **Phoenix**: Grok-based ML scoring and retrieval (`phoenix/`)
- **Thunder**: In-network post store (`thunder/`)
- **Candidate Pipeline**: Reusable pipeline framework (`candidate-pipeline/`)

Key scoring files analyzed:
- `home-mixer/scorers/weighted_scorer.rs`
- `home-mixer/scorers/phoenix_scorer.rs`
- `home-mixer/scorers/author_diversity_scorer.rs`
- `home-mixer/scorers/oon_scorer.rs`
- `phoenix/recsys_model.py`
- `phoenix/grok.py`

---

*Made with 💙 for the X community*
