---
name: seo-guidelines
description: SEO rules, keyword targets, meta tag specifications, and content optimization guidelines for BZ platform content
---

# SEO Guidelines for BZ Platform Content

These guidelines define the SEO standards every page must meet before publishing to the BZ platform. All content agents must apply these rules during content generation and validation.

---

## Keyword Density

- **Primary keyword**: Target density of **1-3%** of total word count. Exceeding 3% risks keyword stuffing penalties; falling below 1% weakens relevance signals.
- **Secondary keywords**: Target density of **0.5-1.5%** each. Use 2-4 secondary keywords per page.
- **Placement requirements**:
  - Primary keyword must appear in the first 100 words.
  - Primary keyword must appear in the last 100 words.
  - Primary keyword must appear in at least one H2 heading.
  - Distribute keyword usage naturally throughout the content; avoid clustering in a single section.
- **Calculation**: `(keyword occurrences / total words) * 100`. Count exact-match and close variations separately.

---

## Meta Tags

### Title Tag
- **Maximum length**: 60 characters (including spaces).
- **Primary keyword** must appear near the start of the title (within the first 30 characters).
- Format pattern: `{Primary Keyword} - {Value Proposition} | BZ`
- Do not duplicate the H1 tag verbatim; rephrase for the title tag.
- Every page must have a unique title tag.

### Meta Description
- **Maximum length**: 160 characters (including spaces).
- Must include the **primary keyword** at least once.
- Must include a **call-to-action** (e.g., "Compare now", "Find the best deals", "See our top picks").
- Write as a compelling summary that encourages click-through from search results.
- Do not use quotes or special characters that may be truncated in SERPs.

### Canonical URL
- Every page must specify a canonical URL.
- Canonical must match the published URL exactly (protocol, trailing slash, etc.).

---

## Heading Hierarchy

- **H1**: Use exactly **once per page**. This is the page title. Must contain the primary keyword.
- **H2**: Use for main content sections. Include the primary or a secondary keyword in **at least 40%** of H2 headings.
- **H3**: Use for subsections within H2 sections. Use keywords where natural but do not force them.
- **H4-H6**: Use sparingly for deeply nested content. No keyword requirements.
- **Rules**:
  - Never skip heading levels (e.g., do not jump from H2 to H4).
  - Every section of content must have a heading; no large blocks of text without a heading above them.
  - Headings must be descriptive and informative, not vague ("More Info" is bad; "Battery Life Comparison" is good).

---

## Content Structure

### Introduction (100-200 words)
- Open with a hook that addresses the reader's intent or pain point.
- Include the **primary keyword in the first paragraph**.
- Set expectations for what the page covers.
- Do not include CTAs in the introduction.

### Body Sections
- Each section must have a **clear H2 or H3 heading**.
- Each section should focus on a single topic or aspect.
- Use data, examples, or product details to substantiate claims.
- Maintain logical flow from one section to the next.
- Target **200-500 words per section**.

### Conclusion
- Summarize key points or recommendations.
- Include a **clear CTA** directing the reader to take action (compare products, check prices, read related content).
- Include the primary keyword at least once.

---

## Internal Links

- **Minimum 3 internal links per page**. More is acceptable if relevant and natural.
- **Anchor text rules**:
  - Use **descriptive anchor text** that tells the reader what they will find. Examples: "our guide to noise-cancelling headphones", "top wireless earbuds under $100".
  - **Never** use generic anchor text like "click here", "read more", "this page", or "learn more".
  - Vary anchor text across links; do not repeat the same anchor for different URLs.
- **Link targets**:
  - Link to related **category pages** and **product pages** within the BZ site.
  - Link to **supporting content** (buying guides, comparison pages, reviews).
  - Do not link to external competitor sites.
- **Placement**: Distribute internal links throughout the content, not clustered in one section.

---

## Image SEO

- **Alt text**: Every image **must** have alt text.
  - Include the relevant keyword where it fits naturally (do not keyword-stuff alt text).
  - Describe what the image shows. Example: `alt="Sony WH-1000XM5 wireless headphones in black on a desk"`.
  - Maximum 125 characters.
- **Filenames**: Use **kebab-case** descriptive filenames. Example: `sony-wh-1000xm5-front-view.jpg`. Never use generic names like `image1.jpg` or `screenshot.png`.
- **Dimensions**: Always specify `width` and `height` attributes to prevent layout shift (CLS).
- **Format**: Prefer WebP with JPEG fallback. Use PNG only for graphics/logos with transparency.
- **File size**: Optimize to under 200KB per image where possible.

---

## Readability

- **Paragraph length**: Maximum **3-4 sentences** per paragraph. Break up long paragraphs.
- **Sentence length**: Vary between short (8-12 words) and medium (15-20 words). Avoid sentences over 25 words.
- **Bullet lists**: Use bullet or numbered lists whenever presenting **3 or more items** (features, benefits, steps, options).
- **Transition words**: Use transition phrases between sections and paragraphs to maintain flow. Examples: "On the other hand", "In addition", "Here's what to consider", "That said".
- **Active voice**: Prefer active voice over passive. "The headphones deliver clear bass" not "Clear bass is delivered by the headphones".
- **Jargon**: Define technical terms on first use or avoid them if a simpler alternative exists.

---

## Schema Markup

Each page type must include the appropriate structured data schema:

| Page Type          | Schema Type   | Required Properties                                                        |
|--------------------|---------------|----------------------------------------------------------------------------|
| Product pages      | `Product`     | name, description, image, brand, offers (price, currency, availability)    |
| Blog posts         | `Article`     | headline, datePublished, dateModified, author, image, publisher            |
| Landing pages      | `WebPage`     | name, description, url, publisher                                          |
| Comparison pages   | `WebPage`     | name, description, url, publisher (with ItemList for compared products)    |
| FAQ sections       | `FAQPage`     | mainEntity[] with Question and acceptedAnswer                              |

- Schema must be valid JSON-LD embedded in a `<script type="application/ld+json">` block.
- Validate schema against Google's Rich Results Test requirements.

---

## URL Structure

- Use **kebab-case** slugs: lowercase, words separated by hyphens.
- **Maximum 5 words** in the slug (excluding stop words like "the", "and", "for").
- Include the **primary keyword** in the slug.
- Do not include dates, IDs, or query parameters in the slug.
- Examples:
  - Good: `/best-wireless-headphones`
  - Good: `/noise-cancelling-earbuds-guide`
  - Bad: `/best-wireless-headphones-for-working-out-at-the-gym-2024`
  - Bad: `/page?id=12345`

---

## SEO Score Calculation

Every page receives an SEO score out of 100 points. The score determines pass/fail status.

| Category        | Max Points | Criteria                                                                                              |
|-----------------|------------|-------------------------------------------------------------------------------------------------------|
| Keyword Density | 25         | Primary keyword in 1-3% range (15pts), secondary keywords in 0.5-1.5% range (5pts), keyword in first 100 words (5pts) |
| Headings        | 20         | H1 present and unique (5pts), heading hierarchy valid (5pts), keywords in 40%+ of H2s (5pts), no skipped levels (5pts) |
| Meta Tags       | 20         | Title tag within 60 chars with keyword (7pts), meta description within 160 chars with CTA (7pts), canonical URL set (6pts) |
| Internal Links  | 15         | Minimum 3 links present (5pts), descriptive anchor text on all links (5pts), links to relevant pages (5pts)             |
| Images          | 10         | All images have alt text (4pts), keywords in alt text where natural (3pts), dimensions specified (3pts)                  |
| Readability     | 10         | Short paragraphs (3pts), bullet lists used appropriately (3pts), transition words present (2pts), active voice (2pts)    |

### Thresholds

- **PASS**: Score >= **70** out of 100
- **FAIL**: Score < **70** out of 100

A failing page must not be published. Fix the deficient areas and re-score before proceeding.
