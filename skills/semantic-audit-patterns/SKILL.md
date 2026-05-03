---
name: semantic-audit-patterns
description: Semantic audit rules for competitive content analysis. Defines topic clustering, importance scoring, gap detection, and critical omission identification for iGaming/betting content.
---

# Semantic Audit Patterns

This skill provides the rules, scoring frameworks, and reference data for competitive content gap analysis.

---

## Topic Clustering Rules

### Synonym Groups (Treat As One Topic)

When analyzing content, these synonym clusters should be recognized as the same topic:

| Cluster Name | Variations |
|---|---|
| Payment Methods | Deposit Options, Banking, Payment Systems, Withdrawal Methods, Funded Accounts, Money Transfer |
| Mobile/App | Mobile Experience, Mobile Betting, Native App, iOS, Android, Installation, Download |
| Live Betting | In-Play Betting, Live Markets, Real-Time Odds, Live Streaming, Live Actions |
| Account Security | Safety, Trust, Encryption, Licensing, Regulation, Verification, KYC, ID Verification |
| Customer Support | Help, Support, Contact, Service, Response Time, Availability, Live Chat, Email Support |
| Odds Quality | Competitive Odds, Market Odds, Odds Format, Decimal vs Fractional |
| Sports Coverage | Sports Markets, Event Availability, Leagues, Tournaments, Categories, Betting Markets |
| Responsible Gambling | Gambling Control, Limits, Self-Exclusion, Addiction Resources, Problem Gambling |

### Bonus & Promotion Clusters (Separate Distinct Types - NOT Synonyms)

These bonus and promotion types are **NOT synonyms** — treat each as distinct, separate topics:

| Bonus/Promotion Type | Distinct When Mentioned |
|---|---|
| Welcome Bonus | Sign-up bonus, first deposit bonus, new player bonus |
| Promotional Codes | Promo codes, bonus codes, coupon codes, referral codes |
| Reload Bonus | Reload offer, top-up bonus, additional deposit bonus |
| Free Bet | Freebet, risk-free bet, complimentary bet, no-risk bet |
| Cashback | Cash back, rebate, loss recovery, bet refund |
| Loyalty Program | VIP rewards, loyalty points, tier rewards, member rewards, progression |
| Referral Bonus | Refer a friend, friend bonus, referral reward, invite bonus |
| No Deposit Bonus | Deposit-free bonus, free play credit, instant bonus |
| Seasonal Promotion | Holiday bonus, special event offer, limited-time promotion, seasonal deal |

### Betting-Specific Entities to Recognize

These are core betting/iGaming concepts that should be identified as distinct topics:

**Betting Types:**
- Asian Handicap
- Over/Under
- Parlay / Accumulator
- Spread Betting
- Moneyline
- Prop Bets
- Exchange Betting
- Live Betting / In-Play

**Account Features:**
- Rollover (wagering requirement)
- Cash-out
- Bet Slip / Betslip
- Bet Builder
- Combo Bet
- Multi Bet
- Free Bet

**Operator Features:**
- Loyalty Program
- VIP Program
- Affiliate Program
- Referral Bonus
- Risk-Free Bet
- Early Payout
- Bet Boost

**Regulatory/Trust:**
- License / Licensed
- Jurisdiction
- RTP (Return to Player)
- Fair Play
- Audited
- Compliance

---

## Importance Scoring Rubric

### Weight Assignment

When analyzing topics in **source content**, assign importance based on:

#### Hierarchy Weight (High Impact)
- **H2 heading**: 3 points
- **H3 heading**: 2 points
- **H4+ heading**: 1 point
- **Inline (no dedicated heading)**: 0 points

#### Depth Weight (Medium Impact)
- **1-2 dedicated paragraphs**: 1 point
- **3-4 paragraphs**: 2 points
- **5+ paragraphs or dedicated section**: 3 points

#### Position Weight (Bonus)
- **Mentioned in first 200 words (intro)**: +2 points
- **Primary content area (middle 60%)**: +1 point
- **Conclusion/tail section**: +0 points

#### Total Importance Score Calculation


### Example Scoring

**Example 1: "Live Streaming"**
- Found under H2 heading: +3 (hierarchy)
- Covered in 2 detailed paragraphs: +1 (depth)
- Mentioned in intro: +2 (position)
- **Score: 6 points = MEDIUM importance**

**Example 2: "Payment Methods"**
- Found under H2 heading: +3 (hierarchy)
- Covered in 5+ paragraph section with table: +3 (depth)
- NOT mentioned in intro: +0 (position)
- **Score: 6 points = MEDIUM importance**

**Example 3: "Complaint Resolution Time"**
- Mentioned inline, no dedicated heading: +0 (hierarchy)
- Covered in 1 sentence: +1 (depth)
- In conclusion: +0 (position)
- **Score: 1 point = LOW importance**

---

## Gap Detection Logic

### Saturation Ranking

For each gap (topic found in competitors but absent from source):

1. **Count competitor mention**: How many of the N analyzed competitors mention this topic?
2. **Format**: "Mentioned by X/N competitors"
3. **Sort by descending saturation**: Topics covered by more competitors appear first

**Example:**
- "VIP Program": Mentioned by 4/5 competitors → high saturation (priority gap)
- "Crypto Payments": Mentioned by 1/5 competitors → low saturation (niche gap)

### Critical Omission Flag

A gap becomes a **CRITICAL OMISSION** if it meets BOTH conditions:



**Examples:**

**Critical Omission:**
- Topic: "Rollover Requirements"
- Market Research says: "Critical—competitors emphasize wagering transparency"
- Saturation: 4/5 competitors cover this
- → FLAG AS CRITICAL, recommend adding

**Optional Gap:**
- Topic: "Crypto Payment Methods"
- Market Research is silent on it
- Saturation: 2/5 competitors mention
- → Optional gap (monitor but not urgent)

---

## De-noising Rules for Content Extraction

### Always Remove (UI/Navigation Boilerplate)
- Navigation menus, breadcrumbs, header/footer text
- "Login", "Sign Up", "Create Account", account management UI
- Related posts/recommendations sidebars
- Comments, user reviews, social media embeds
- Ads, pop-ups, modals (unless content-specific)
- Cookie notices, privacy banners, GDPR alerts
- Generic legal boilerplate (T&Cs, privacy policy text) — unless operator-specific

### Always Keep (Editorial Content)
- Main article headlines and body text
- Section headings (H1-H6 that are part of article structure)
- Data tables, comparison matrices, charts (when semantic, not decorative)
- Embedded quotes from sources/experts
- Image captions describing content
- Structured lists (pros/cons, features, etc.)

---

## Output Table Templates

### Table 1: Unique Subjects (USPs)

| Importance | Topic | Logic for Importance | Match in Market Research? |
|---|---|---|---|
| HIGH | Payment Methods Transparency | **H2 heading** (3pts) + **5 paragraphs** (3pts) + **intro mention** (2pts) = 8/8 | Yes—"Transparency in fees" flagged as P0 |
| MEDIUM | Free Bet Rollover Rules | **H3 heading** (2pts) + **3 paragraphs** (2pts) + **no intro** (0pts) = 4/8 | No—inferred from user intent |
| LOW | Operator Founding Year | **Inline** (0pts) + **1 mention** (1pt) + **conclusion** (0pts) = 1/8 | No |

### Table 2: Missing Subjects (Gaps)

| Topic | Saturation | Competitor Sources | Critical? |
|---|---|---|---|
| VIP Loyalty Program | 4/5 | [Competitor A](url), [Competitor B](url), [Competitor D](url), [Competitor E](url) | ⚠️ YES—"Loyalty" is P1 keyword |
| Cryptocurrency Deposits | 2/5 | [Competitor C](url), [Competitor E](url) | No—Not in Market Research, niche interest |
| Affiliate Program | 3/5 | [Competitor A](url), [Competitor B](url), [Competitor D](url) | ⚠️ YES—"Affiliate" flagged P0, 3/5 saturation |

### Crawl Status Section

List each competitor URL with result:



---

## Best Practices & Guidelines

### No Hallucination Rule

- **Every topic name must be directly quoted** from source/competitor text. If unsure, ask.
- **Never paraphrase topics**—use exact phrases from headings or section content.
- **Never infer topics** not explicitly stated in text.

### Context Awareness for Betting Content

Betting sites often have boilerplate content (T&Cs, responsible gambling disclaimers). When analyzing gaps:

- **Ignore**: Standard T&Cs, generic responsible gambling notices, cookie policies
- **Focus on**: Unique operator strengths, betting functionality details, user experience differentiation, operator-specific terms
- **Recognize**: Industry jargon ("rollover", "VIP", "casino integration", bonus terms, etc.)

### Citation of Sources

- Every gap must list which competitors mention it, with hyperlinked URLs
- Every USP should reference if it matches market research or KW research
- Critical Omissions must cite the source that flags them as important (Market Research priority level or KW Research keyword)

### Bonus Type Distinction

When analyzing bonus/promotion content, always distinguish between bonus types. For example:

- "We offer bonuses" = vague, not a topic
- "Welcome Bonus 100% up to R$500" = distinct USP
- "Promotional Codes SUMMER20" = separate topic from Welcome Bonus
- "Cashback 10% on losses" = different from reload bonus
- "VIP Loyalty Tier Program" = distinct from general Welcome Bonus

Each bonus/promotion type is analyzed independently for USPs and gaps.
