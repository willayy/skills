---
name: finding-research-papers
description: Instructions for searching academic paper MCP servers, pooling results, and removing duplicates; use when asked to find research papers on a topic. Do not use for general questions (use answering-questions instead), citing sources in prose (use using-sources instead), or reading and caching local documents or PDFs (use reading-texts instead).
---

# Finding Research Papers

Instructions for searching academic paper MCP servers, pooling results, and removing duplicate entries. Use this skill when asked to find research papers about a topic.

- **Query all academic search MCP servers:** Identify every available academic paper search MCP server (for example, arXiv, IEEE Xplore, Semantic Scholar, and Google Scholar) and run the search query across all of them, executing queries in parallel when supported.
- **Report unavailable servers:** If any academic search MCP server fails, times out, or lacks authentication, continue searching the remaining servers and explicitly report which server failed and why.
- **Pool and deduplicate results:** Combine all returned papers into one list and remove duplicates so no paper is shown more than once, following these steps:
  1. **Match by canonical identifier:** Treat entries sharing the same DOI, arXiv ID, or publisher document ID as the same paper.
  2. **Match by normalized title:** When identifiers are missing, compare lowercase titles with punctuation and extra whitespace stripped, confirming with authors or publication year to avoid collapsing distinct works.
  3. **Merge duplicate metadata:** Keep the most complete record (title, authors, year, venue, link or identifier, and summary) and record every MCP server that returned the paper.
- **Present the pooled list:** Output the deduplicated papers ordered by relevance to the topic, listing each paper's title, authors, publication year, link or identifier, and the MCP servers where it was found.
