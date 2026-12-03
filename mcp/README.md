# SEO Content Machine MCP server

Connects Claude Code, Codex, Claude Desktop or any MCP client to [SEO Content Machine](https://seocontentmachine.com/?utm_source=npm-mcp&utm_medium=mcp&utm_campaign=npm&utm_content=readme) (SCM), the desktop SEO workspace.

Your assistant can then plan SEO pages in SCM and have SCM write them:

- plan pages in an SEO Workspace: the brief, the page list and the site plan of hubs and the pages under them
- read the Workspace's pages, site plan and the Search Console data the user imported in the app
- hand a batch of pages to a Page Pipeline, which researches, writes and reviews each page and saves it as a draft
- follow the run, read the drafts and their review scores, and resume or stop a run

The user reviews and publishes the drafts in the SCM app.

Your assistant can also create and run SCM's other tasks and read their results: article scraping from search results, site crawls, search result lists, Google Maps listings, YouTube subtitles and archive.org downloads. The work runs inside the SCM app on your machine, with its own browser and task queue.

## Requirements

- SEO Content Machine running on the same machine, on Windows, Mac or Linux. There is a [14-day free trial](https://seocontentmachine.com/members/signup/trial?utm_source=npm-mcp&utm_medium=mcp&utm_campaign=npm&utm_content=readme_trial), no card needed.
- Node.js 18 or newer.

## Setup

Claude Code:

```
claude mcp add scm -- npx -y seo-content-machine-mcp
```

Any other MCP client, in its config file:

```json
{
  "mcpServers": {
    "scm": {
      "command": "npx",
      "args": ["-y", "seo-content-machine-mcp"]
    }
  }
}
```

If you set an API key in SCM (Settings > App > Api secret key), pass it as `SCM_API_KEY`. If SCM's API runs somewhere other than `http://localhost:8008`, set `SCM_API_URL`.

## Tools

| Tool | What it does |
| --- | --- |
| `seo_workspace_create` | Create an empty SEO Workspace |
| `workspace_query` | Read an SEO Workspace: its pages, site plan, brief, documents, crawl and Search Console data |
| `workspace_write` | Add or update pages, the site plan, the brief or documents in an SEO Workspace, with undo in the app |
| `workspace_create_pages` | Hand SEO Workspace pages to a Page Pipeline, which researches, writes and reviews each one as a draft |
| `workspace_documents_edit` | Replace exact text in one SEO Workspace document |
| `task_list`, `task_get`, `task_results` | List SCM tasks, read one with its log, read the result rows of its last run, which point to its output files |
| `task_run`, `task_cancel`, `task_delete` | Start (or start over with `fromStart`), stop or delete a task |
| `page_pipeline_upsert` | Create or change a Page Pipeline: AI pages from page templates, or articles scraped from search results, for a list of keywords |
| `dynamic_pages_create` | Extract values from rendered pages into CSV with CSS selectors |
| `static_pages_create` | Fetch pages without a browser and save each as a cleaned article |
| `site_crawler_create` | Crawl a site and save the links it finds |
| `url_finder_create` | Search a list of queries and save every result to one CSV of query, rank, url and title |
| `youtube_subtitles_create` | Save the subtitles of YouTube videos, from video URLs or keyword searches |
| `web_archives_create` | Download the newest archive.org copy of each page on a domain |
| `local_listings_create` | Scrape Google Maps listings, such as "plumbers in denver" |
| `web_search`, `browser_open`, `cdp_open` | Search the web, read a page, or drive a real browser |
| `render_pdf` | Print an HTML document to a PDF file |

## How it works

SCM serves MCP over HTTP at `/mcp` inside the app. This package is a small stdio relay: the client talks to it over stdin and stdout, and it forwards each message to the app. You can start SCM before or after your MCP client. While SCM is closed the server lists no tools, and it tells the client to list them again once SCM starts. Tool calls made while SCM is closed return an error that says to start it.
