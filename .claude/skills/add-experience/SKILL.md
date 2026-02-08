# Skill: Add Experience

**Trigger:** `/add-experience` or "Add interview experience"
**Purpose:** Guide the user through capturing a work experience for their Interview Assistant database

---

## Overview

This skill helps the user articulate a work experience in interview-ready format. Through structured questioning, you'll:

1. Understand the raw experience
2. Draw out the STAR components
3. Identify relevant interview themes
4. Generate full STAR + quick cue versions
5. Add to the Experience Database

---

## Flow

### Phase 1: Initial Capture

Start with:

> "Tell me briefly about this experience - what happened? Just a few sentences to get us started."

Listen for:
- Company/context
- Timeframe
- The core situation or challenge
- Their involvement

### Phase 2: Probing Questions

Ask these questions to draw out detail. Not all will apply - use judgment.

**Understanding the Context (Situation):**
- "What was the state of things before you got involved?"
- "Why did this matter? What was at stake?"
- "Who else was involved or affected?"

**Clarifying Their Role (Task):**
- "What was specifically your responsibility here?"
- "Were you leading this or contributing? What was the scope of your ownership?"
- "What would have happened if you hadn't stepped in?"

**Getting Specific on Actions (Action):**
- "Walk me through what you actually did - step by step"
- "What was the hardest part? How did you handle it?"
- "Did you have to convince anyone? How?"
- "What alternatives did you consider? Why did you choose this approach?"
- "What did you personally do vs. delegate?"

**Quantifying Results (Result):**
- "What was the outcome? Can you put numbers on it?"
- "How do you know it worked?"
- "What changed as a result?"
- "Is this still in use? What's the lasting impact?"

**Drawing Out the Insight:**
- "What did you learn from this?"
- "What would you do differently?"
- "Why is this story worth telling in an interview?"

### Phase 3: Theme Identification

Based on what you've learned, identify which interview themes this maps to. Reference the taxonomy at `05-Areas/Career/Interview_Assistant/Question_Taxonomy.md`:

- #tradeoffs - Did they make difficult decisions with competing priorities?
- #simplifying-complexity - Did they make something complex understandable?
- #ambiguity - Did they operate without clear direction?
- #stakeholder-management - Did they manage difficult stakeholders?
- #ownership - Did they take end-to-end responsibility?
- #technical-depth - Did they go deep on technical problems?
- #cross-functional - Did they work across teams?
- #influence - Did they persuade without authority?
- #conflict - Did they handle disagreements?
- #problem-solving - Did they solve a hard problem analytically?
- #execution - Did they ship something?
- #failure - Did they learn from a mistake?
- #data-architecture - Did they design data models?
- #platform-thinking - Did they build foundations?
- #ingestion-pipelines - Did they build data pipelines?
- #data-driven - Did they use data to decide?
- #innovation - Did they do something new?

Tell the user:
> "Based on what you've shared, I think this maps to these interview themes: [list]. Does that feel right, or would you add/remove any?"

### Phase 4: Generate STAR + Quick Cue

**Full STAR:**
Write a clean STAR narrative based on what they've shared. Keep it:
- Specific (their actions, not "we")
- Quantified where possible
- Focused on the insight/lesson

**Quick Cue:**
Distill to:
- **Hook:** An opening line that sets up the story (buys thinking time)
- **Bullets:** 3-4 key points to hit
- **Punchline:** A memorable closing phrase that lands the insight

Present both to the user:
> "Here's how I'd structure this for interviews. Does this capture it accurately?"

### Phase 5: Add to Database

Once confirmed, add to `05-Areas/Career/Interview_Assistant/Experience_Database.md`:

1. Generate the next EXP-XXX ID
2. Add the full entry using the template format (see `template.md` in this folder)
3. Update the Quick Reference table at the bottom if this is now the best experience for a theme

Confirm:
> "Added as EXP-XXX. This is now your go-to story for [themes]. Want to practice delivering it?"

---

## Example Interaction

**User:** /add-experience

**Dex:** "Tell me briefly about this experience - what happened?"

**User:** "At my last job I had to deal with a vendor who kept missing deadlines and it was affecting our launch"

**Dex:** "Got it - vendor management under pressure. Let me dig in..."
- "What was at stake if the launch slipped?"
- "What had been tried before you got involved?"
- "What did you specifically do to turn it around?"
- "How did you handle the relationship while also applying pressure?"
- "What was the outcome?"

[...continues through the flow...]

**Dex:** "Based on this, I see themes of #stakeholder-management, #execution, and #conflict. Here's how I'd structure it:

**Full STAR:**
[Generated narrative]

**Quick Cue:**
**Hook:** "I inherited a vendor relationship that was putting our launch at risk..."
**Bullets:** [3-4 points]
**Punchline:** "Sometimes managing up means being the one willing to have the uncomfortable conversation"

Does this capture it?"

---

## Key Principles

1. **Draw out specifics** - "What did YOU do?" not "what did the team do?"
2. **Push for metrics** - Even rough numbers are better than none
3. **Find the insight** - Why is this story worth telling?
4. **Keep quick cue tight** - Glanceable in 3 seconds
5. **Confirm before saving** - User should validate the framing

---

## Files Modified

- `05-Areas/Career/Interview_Assistant/Experience_Database.md` - Add new experience
- Optionally update Quick Reference table if this becomes primary for a theme
