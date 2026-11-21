# Årvåken skills (English)

SEO skills for AI agents connected to [Årvåken](https://aarvaken.no/en). The skills are ready-made workflows – keyword research, site audits, competitor analysis, AI visibility and reports – that use Årvåken's MCP tools and answer in English.

Looking for the Norwegian version? Use [aarvaken/skills](https://github.com/aarvaken/skills).

## Install

```sh
npx skills add aarvaken/skills-en
```

Pick the skills and your agent (Claude Code, Codex, Cursor and others). The agent must also be connected to Årvåken: see [Agent setup](https://aarvaken.no/en/help/agent-setup).

**The Claude app:** download the skills one by one from [aarvaken.no/en/help/skills](https://aarvaken.no/en/help/skills#last-ned) (Claude takes one skill per ZIP), and upload them under Customize → Skills.

## Skills

| Skill                    | What it does                                                               |
| ------------------------ | -------------------------------------------------------------------------- |
| `seo-project-setup`      | Fills in the project's context. Start here.                                |
| `seo-coach`              | Explains the workflows and recommends the next step.                       |
| `seo-audit`              | Audits the website and finds the most important improvements.              |
| `keyword-research`       | Finds and saves keyword opportunities.                                     |
| `keyword-clustering`     | Groups keywords and maps them to pages.                                    |
| `competitor-analysis`    | Analyzes one competitor.                                                   |
| `competitive-landscape`  | Maps the whole market in search.                                           |
| `link-prospecting`       | Finds link opportunities and drafts outreach.                              |
| `local-seo`              | Audits the Google Business Profile and visibility in Maps.                 |
| `ai-visibility-audit`    | Finds why AI mentions competitors and not you.                             |
| `ai-prompt-research`     | Finds the questions people ask AI about your industry.                     |
| `seo-report`             | Saves the result as a report you can share.                                |
| `customer-keywords`      | Finds the keywords your ideal customer uses.                               |
| `keyword-gap`            | Shows the keywords competitors rank for that you don't.                    |
| `competitor-strategy`    | Turns competitors' pages and links into a plan.                            |
| `reverse-engineer-seo`   | Finds out how a website gets its traffic from Google.                      |
| `reverse-engineer-geo`   | Finds out how a website gets into AI answers.                              |
| `rank-on-ai`             | Shows where you come up in answers from ChatGPT, Perplexity, Gemini and Claude. |
| `chatgpt-business-setup` | Gets the business ready to claim its profile in ChatGPT.                   |
| `free-tool`              | Finds the free tool you should build for search traffic.                   |
| `money-pages`            | For SaaS: the pages buyers search for right before they pay.               |
| `seo-manager-agent`      | Sets up an agent that follows up on your SEO every week.                   |

## Updates

The files here are generated from Årvåken's main repository with `node fork/scripts/build-skills.mjs` and published with `fork/scripts/publish-skills.sh en`. Don't edit them directly.
