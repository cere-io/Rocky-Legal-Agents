# Connecting to the CEF PR Tracker

This action fires on every PR event in your repo, forwards the payload to the CEF agent service, and the agent writes a structured entry to a Notion page. You can customize when it runs.

## 1. Add the workflow file

Create `.github/workflows/cef-pr-tracker.yml` in your repo:

```yaml
name: CEF PR Tracker

on:
  pull_request:
    types: [opened, closed, reopened, synchronize] #Customize to when you want it to run

jobs:
  send-pr-event:
    runs-on: ubuntu-latest
    steps:
      - uses: cere-io/cef-github-action@v1
        with:
          wallet_uri:     ${{ secrets.WALLET_URI }}
          ddc_base_url:   ${{ secrets.CEF_DDC_BASE_URL }}
          agent_service:  ${{ secrets.CEF_AGENT_SERVICE }}
          workspace:      ${{ secrets.CEF_WORKSPACE }}
          notion_page_id: ${{ secrets.NOTION_PAGE_ID }}
          notion_api_key: ${{ secrets.NOTION_API_KEY }}
```

## 2. Add secrets to your repo (Or just put it in directly - see my example action below this)

Go to **Settings → Secrets and variables → Actions** and add these secrets - or just add them in the file itself:

| Secret | Description |
| --- | --- |
| `WALLET_URI` | Ed25519 wallet URI — your CEF identity |
| `CEF_DDC_BASE_URL` | DDC base URL for the CEF network |
| `CEF_AGENT_SERVICE` | Public key of the deployed agent service |
| `CEF_WORKSPACE` | CEF Workspace ID |
| `NOTION_PAGE_ID` | ID of the Notion page to write log entries to |
| `NOTION_API_KEY` | Notion integration API key |

## My Action

```yaml
name: CEF PR Tracker

on:
  pull_request:
    types: [opened, closed, reopened, synchronize]

jobs:
  send-pr-event:
    runs-on: ubuntu-latest
    steps:
      - uses: cere-io/Cef-GitHub-Action@master
        with:
          wallet_uri:     ${{ secrets.WALLET_URI }}
          ddc_base_url:   "https://compute-1.devnet.ddc-dragon.com"
          agent_service:  "0x2bc3e8a0d6b12e660f519c74697f0929b9b815afc51544bdef08535a5d1c2d4f"
          workspace:      "2199"
          stream: "stream-fd9b5419"
          event_type: "GITHUB_ACTION_PR_EVENT"
          notion_page_id: "312d800083d6800280a4f83ff7ecba11"
          notion_api_key: ${{ secrets.NOTION_API_KEY }}
```

## 3. Set up Notion - If you don't have notion api key

1. Create (or designate) a Notion page for the execution log.
2. Create a Notion integration at [notion.so/my-integrations](https://www.notion.so/my-integrations) and copy the API key. (I have one so just dm me for key or ask Martijn)
3. Share the Notion page with the integration (open the page → **Share** → invite the integration).
4. Copy the page ID from the URL: `notion.so/<workspace>/<page-id>`.

## How to Get Notion Page ID

Just click share on the notion page and copy the link. The Notion page ID, representing the 32-character hexadecimal string found at the end of the URL.

## What happens on each PR

```
Your repo PR event
  → cef-github-action sends raw PR metadata to CEF
    → githubAgent fetches files + commits via GitHub API
      → prAnalysisAgent (LLM) decides whether/what to log
        → notionAgent writes a structured entry to your Notion page
```

The Notion entry looks like:

```
KD Week YYYY-WW [Month Day - Month Day]
  └── @Month Day, Year
       └── @author
            └── [MERGED] [feature] Refactored the pipeline — PR link
```

## Optional inputs

| Input | Default | Description |
| --- | --- | --- |
| `stream` | `""` | CEF Stream ID |
| `event_type` | `GITHUB_ACTION_PR_EVENT` | CEF event type — only change if the agent is configured for a different type |
| `github_token` | `github.token` | Auto-provided; override only if you need a PAT with elevated permissions |
