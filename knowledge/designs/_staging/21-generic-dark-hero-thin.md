# Design #21 — Generic Dark Hero (THIN — limited content)

**Source:** User paste, batch 1, items 21+22 of 56 (deduplicated — both pastes were identical)

---

⚠️ **THIN EXTRACTION NOTE:** This entry only contains a video URL and one sentence. Most extraction sections will be marked "Not specified — flag for enrichment".

---

## Brief (verbatim)

Create a full-screen dark hero section with a cinematic, premium aesthetic.

Background Video: `https://res.cloudinary.com/dfonotyfb/video/upload/v1775585556/dds3_1_rqhg7x.mp4`

Implement as:

```jsx
<video autoPlay loop muted playsInline className="absolute inset-0 w-full h-full object-cover z-0">
  <source src="https://res.cloudinary.com/dfonotyfb/video/upload/v1775585556/dds3_1_rqhg7x.mp4" type="video/mp4" />
</video>
```

---

## What's known

- **Video host:** Cloudinary (`res.cloudinary.com/dfonotyfb/...`) — not the motionsites CloudFront bucket. **Different toolchain.**
- **Asset name:** `dds3_1_rqhg7x.mp4` — opaque slug, no clue to content
- **Aesthetic intent:** "Dark, cinematic, premium"
- **Implementation:** Standard fullscreen video pattern (autoPlay loop muted playsInline, object-cover, z-0)

## What's NOT known

- Headline, subhead, CTA text
- Font choices
- Color palette beyond "dark"
- Section count (likely just hero)
- Animation choices
- Navigation pattern
- Tech stack details

## Recommendation

This brief is a stub — likely a placeholder or in-progress entry. For meaningful extraction, the user should provide:
- Headline + subhead text
- Color tokens
- Font choices
- CTA copy
- Any specific aesthetic references
