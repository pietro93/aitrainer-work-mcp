# aitrainer.work MCP server

Search open AI training and AI evaluation jobs across 20+ platforms, matched to your background, with pay, eligible countries and interview prep.

aitrainer.work is a job search for AI training work: paid remote roles where people train and evaluate AI models, such as rating answers, writing expert prompts or reviewing code.

It searches open roles from more than 20 platforms, including micro1, Outlier, Handshake AI and Turing. Describe your background ("I'm a registered nurse in Canada", "I'm a software engineer who writes TypeScript") and it returns the closest matching roles, each with the reason it matched: the countries it is open to, the language it needs, a skill it uses or its field.

Each role shows the hourly pay range as the listing states it (estimates are labelled as estimates), eligible countries, weekly hours and whether it has an interview. You can also ask for one role's full details, compare platforms by open roles and typical pay, see current pay statistics for the market, and get ready for a platform's interview with practice questions for your role.

Every result links to the role's page on aitrainer.work, where you read the full listing and apply. The server is read-only, needs no account and stores nothing about you.

## Connect

Server URL (Streamable HTTP, no authentication):

```
https://aitrainer.work/mcp
```

**Gemini CLI**

```
gemini extensions install https://github.com/pietro93/aitrainer-work-mcp
```

**Claude, Cursor, VS Code and other MCP clients**

```json
{
  "mcpServers": {
    "aitrainer-work": {
      "url": "https://aitrainer.work/mcp"
    }
  }
}
```

**ChatGPT:** [add the app](https://chatgpt.com/plugins/plugin_asdk_app_6ae03b70281c8191b2036bffe2c1ab82).

## Tools

| Tool | What it does |
|---|---|
| `match_jobs_to_profile` | Ranks open roles against your role, skills, languages and country, with the reason each one matched |
| `search_jobs` | Keyword search, with filters for platform, field, country and minimum hourly pay |
| `get_job` | One role's full details |
| `list_platforms` | Platforms with open roles, median hourly pay, payout speed and availability |
| `get_pay_stats` | Current pay statistics for the market |
| `get_interview_prep` | A platform's hiring steps and practice questions for your role |

All tools are read-only.

## Data and licence

Job data is from [aitrainer.work](https://aitrainer.work), licensed under CC BY 4.0. Docs: [aitrainer.work/open-data](https://aitrainer.work/open-data#mcp). Privacy: [aitrainer.work/privacy](https://aitrainer.work/privacy).
