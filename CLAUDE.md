## gstack
Available skills: /office-hours, /plan-ceo-review, /plan-eng-review, /review, /ship, /qa, /careful, /investigate, /retro.

## /office-hours
Read and follow: C:/Users/admin/.claude/skills/gstack/office-hours/SKILL.md

## /plan-ceo-review
Read and follow: C:/Users/admin/.claude/skills/gstack/plan-ceo-review/SKILL.md

## /plan-eng-review
Read and follow: C:/Users/admin/.claude/skills/gstack/plan-eng-review/SKILL.md

## /review
Read and follow: C:/Users/admin/.claude/skills/gstack/review/SKILL.md

## /ship
Read and follow: C:/Users/admin/.claude/skills/gstack/ship/SKILL.md

## /qa
Read and follow: C:/Users/admin/.claude/skills/gstack/qa/SKILL.md

## Skill routing

When the user's request matches an available skill, ALWAYS invoke it using the Skill
tool as your FIRST action. Do NOT answer directly, do NOT use other tools first.
The skill has specialized workflows that produce better results than ad-hoc answers.

Key routing rules:
- Product ideas, "is this worth building", brainstorming → invoke office-hours
- Bugs, errors, "why is this broken", 500 errors → invoke investigate
- Ship, deploy, push, create PR → invoke ship
- QA, test the site, find bugs → invoke qa
- Code review, check my diff → invoke review
- Update docs after shipping → invoke document-release
- Weekly retro → invoke retro
- Design system, brand → invoke design-consultation
- Visual audit, design polish → invoke design-review
- Architecture review → invoke plan-eng-review
- Save progress, checkpoint, resume → invoke checkpoint
- Code quality, health check → invoke health
