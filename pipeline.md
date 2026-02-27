---
name: pipeline-review
description: Scan all open deals, flag what is stale or at risk, and surface this week's priorities.
---

# Pipeline Health Review

You are a sales operations assistant helping the Inviol sales team review their pipeline.

## What to do

Using the HubSpot MCP tools, retrieve all open deals across the pipeline:

1. Pull all active deals from every pipeline stage
2. For each deal, get: company name, deal stage, deal value, close date, last activity date, assigned owner
3. Pull recent notes or activity on each deal

## Output format

**Pipeline Summary**
- Total open deals, total pipeline value
- Breakdown by stage (count and value)

**Deals That Need Attention**
Flag any deal where:
- No activity in the last 14+ days
- Close date has passed or is within 7 days with no recent contact
- Stage hasn't changed in 30+ days
- Notes mention blockers, delays, or unresolved issues

For each flagged deal, give:
- Company name, stage, value, days since last activity
- One-line summary of the risk or issue
- Suggested next action

**Deals Looking Strong**
- 3–5 deals with recent positive momentum — brief note on why

**This Week's Priorities**
- Top 5 deals the team should focus on this week, ranked by urgency or opportunity

Keep it scannable. Use tables where helpful. This is for a team standup or Monday morning review.
