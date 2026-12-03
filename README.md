# SEO Content Machine plugin for Claude Code

[![gitTerebi/seo-content-machine-plugin MCP server](https://glama.ai/mcp/servers/gitTerebi/seo-content-machine-plugin/badges/score.svg)](https://glama.ai/mcp/servers/gitTerebi/seo-content-machine-plugin)

Lets Claude Code plan SEO pages with [SEO Content Machine](https://seocontentmachine.com/?utm_source=npm-mcp&utm_medium=mcp&utm_campaign=github&utm_content=readme) (SCM), the desktop SEO workspace, and have SCM write them:

- plan pages in an SEO Workspace: the brief, the page list and the site plan of hubs and the pages under them
- read the Workspace's pages, site plan and the Search Console data the user imported in the app
- hand a batch of pages to a Page Pipeline, which researches, writes and reviews each page and saves it as a draft
- follow the run, read the drafts and their review scores, and resume or stop a run

The user reviews and publishes the drafts in the SCM app.

Claude can also create and run SCM's other tasks and read their results:

- scrape articles from search results for a keyword list
- crawl a site and list its internal links
- list the search results for a set of queries
- pull Google Maps listings with ratings and reviews
- save the subtitles of YouTube videos
- download archive.org copies of a site
- extract values from pages into CSV

The plugin adds SCM's MCP server and two skills: `scm`, which shows Claude how to use the tools, and `local-seo`, which plans and writes local service pages for every service in every town a business covers.

## Requirements

- SEO Content Machine running on the same machine, on Windows, Mac or Linux. SCM is a paid app with a [14-day free trial](https://seocontentmachine.com/members/signup/trial?utm_source=npm-mcp&utm_medium=mcp&utm_campaign=github&utm_content=readme_trial), no card needed.
- Node.js 18 or newer.

## Install

In Claude Code, type one line:

```
/plugin install seo-content-machine --marketplace gitTerebi/seo-content-machine-plugin
```

Claude Code shows the source and asks once before it adds the marketplace. On Claude Code older than 2.1.275, use the two-step form:

```
/plugin marketplace add gitTerebi/seo-content-machine-plugin
/plugin install seo-content-machine@seo-content-machine
```

From a terminal, the same install is `claude plugin install seo-content-machine --marketplace gitTerebi/seo-content-machine-plugin`.

The plugin works with SCM's default settings. It has two optional settings, which you can change in `/config`:

- **SCM API key**: only if you set one in SCM under Settings > App > Api secret key.
- **SCM API address**: only if SCM's API is not at `http://localhost:8008`.

You can open SCM before or after Claude Code. The SCM tools appear once SCM is running.

## Use

Open SCM, then ask Claude Code for the job, for example:

- "Add these 10 page ideas to my SEO Workspace"
- "Use the local-seo skill to plan service pages for my plumbing business in Austin and its suburbs"
- "Use SCM to find dentists in Austin TX with at least 4 stars"
- "Crawl example.com with SCM and tell me which pages have no internal links"

## What the plugin runs and sends

The MCP server is one file, [mcp/index.mjs](mcp/index.mjs), with no dependencies. Claude Code runs it with Node. It reads messages from Claude Code on stdin and posts each one to SCM's API at the SCM API address, `http://localhost:8008/mcp` by default, with the API key as a Bearer header when you set one. It sends nothing anywhere else.

While SCM is closed, the server checks that address every 5 seconds and tells Claude Code to list the tools again once SCM answers.

The work itself runs inside SCM on your machine. Tasks you start through it browse and scrape the sites and searches you ask for, and write their results to SCM's output folders.

The same server is on npm as [seo-content-machine-mcp](https://www.npmjs.com/package/seo-content-machine-mcp) for other MCP clients.

## License

MIT
