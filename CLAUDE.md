# Business Idea Reviewer — Agent Teams

This project uses Claude Code agent teams to review business ideas. A team lead orchestrates 3 specialist teammates who analyze ideas in parallel, then compiles their findings into a ranked report.

## Project Structure

- `ideas/` — One subfolder per reviewed idea, plus `_ranking.json` for overall rankings
- `templates/` — Prompt templates for each specialist role and the final report

## How to Slugify Idea Names

Convert the idea name to a URL-friendly slug:
- Lowercase everything
- Replace spaces and special characters with hyphens
- Remove consecutive hyphens
- Trim leading/trailing hyphens
- Example: "AI-Powered Personal Finance App" → `ai-powered-personal-finance-app`

## Team Lead Instructions

When the user provides a business idea to review, follow these steps **exactly**:

### Step 1: Create the Idea Folder

Create the directory `ideas/<slug>/` using the slugified idea name.

### Step 2: Spawn 3 Teammates in Parallel

Use the Task tool to spawn **all 3 teammates at the same time** (in a single message with 3 tool calls). Each teammate should:
- Receive the full business idea description from the user
- Receive the contents of their respective prompt template from `templates/`
- Be told the exact output file path to write to
- Use `subagent_type: "general-purpose"`

The 3 teammates are:

1. **Engineer** — Prompt: `templates/engineer-prompt.md` → Output: `ideas/<slug>/engineer.md`
2. **Business Analyst** — Prompt: `templates/business-prompt.md` → Output: `ideas/<slug>/business.md`
3. **Researcher** — Prompt: `templates/researcher-prompt.md` → Output: `ideas/<slug>/researcher.md`

### Step 3: Wait for All Teammates

All 3 teammates must complete before proceeding.

### Step 4: Compile the Final Report

1. Read all 3 teammate output files (`engineer.md`, `business.md`, `researcher.md`)
2. Read the report template from `templates/report-template.md`
3. Compile a final report following the template structure
4. Write it to `ideas/<slug>/<slug>.md`

### Step 5: Update Rankings

1. Read `ideas/_ranking.json`
2. Extract scores from each teammate's analysis
3. Calculate the overall score (average of all 9 individual scores, rounded to 1 decimal)
4. Determine recommendation:
   - Overall score ≥ 7.0 → **Go**
   - Overall score ≥ 5.0 → **Pivot**
   - Overall score < 5.0 → **No-Go**
5. Add the new idea entry and re-sort by `overall_score` descending
6. Write back to `ideas/_ranking.json`

### Step 6: Present Results

Show the user:
- A summary of the final recommendation
- The overall score and breakdown
- Where to find the full report
