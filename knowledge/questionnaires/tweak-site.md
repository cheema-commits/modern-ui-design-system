# Intake Questionnaire — Tweak an Existing Site

> Used by the **site-architect** agent when the user wants changes to an existing site. Shorter than the create-site questionnaire — focused on what's working, what's not, and the desired direction.

## Round 1 — What and where

1. **Where is the site?**
   - Live URL
   - Local repo path
   - Staging URL
   - Just a screenshot / Figma

2. **What kind of change are we talking about?**
   - Single section / component tweak
   - One page redesign
   - Full visual refresh
   - Restructure / IA change
   - Performance optimization
   - Accessibility audit + fix
   - SEO / AIEO improvement
   - Conversion optimization
   - Other (describe)

3. **Is there an existing brief or design system to respect, or is this open?**

## Round 2 — Diagnosis

4. **What's specifically not working?**
   Be concrete. "It looks dated" → which part specifically? Hero? Type? Color? Density?

5. **What IS working that we should preserve?**
   The features/sections/feeling you don't want to lose.

6. **What's the evidence the change is needed?**
   - User feedback / complaints
   - Analytics (bounce, exits, time-on-page)
   - Conversion drop
   - Stakeholder opinion
   - Competitive pressure
   - Just feels stale

## Round 3 — Direction

7. **3 sites that are closer to where you want to be than the current site.**

8. **3 words for the new feeling.**

9. **What's off the table?**
   - Brand colors locked?
   - Framework locked?
   - Tech debt that can't be touched right now?
   - URLs that can't change (SEO equity)?

## Round 4 — Scope and risk

10. **Impact-to-effort priority:**
    - High-impact / low-effort fixes only (surgical)
    - High-impact across the board (we have time)
    - Mix — let me see options ranked

11. **Risk tolerance:**
    - Conservative — preserve all existing patterns, polish only
    - Moderate — change what's clearly broken
    - Aggressive — fix the whole thing, rebuild sections

12. **Who's reviewing?**
    - Just me
    - Founders / leadership
    - Cross-functional review (design, eng, marketing)
    - Customers / users for validation

## Round 5 — Practical

13. **Timeline?**

14. **Should I produce:**
    - Written analysis only
    - Wireframes / outlines
    - Hi-fi mockup of one section
    - Full code changes
    - Phased plan (week 1, week 2, ...)

## After answers

The site-architect:
1. Runs the **design-analyzer** on the current site (if not already analyzed) to capture the baseline
2. Reads playbooks for relevant patterns
3. Writes a tweak-brief at `knowledge/briefs/<date>-<slug>-tweak.md`
4. Proposes **3 concrete moves ranked by impact-to-effort**
5. Asks the user which to proceed with
