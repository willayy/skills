---
name: reading-texts
description: Instructions for reading, converting, and caching text from PDFs, images, links, and other sources; use when reading documents, PDFs, images, or web links. Do not use for checking spelling (use checking-spelling instead), checking grammar (use checking-grammar instead), reviewing content quality (use reviewing-content instead), or editing existing text (use editing-texts instead).
---

# Reading Texts

Instructions for reading texts from PDFs, images, links, and other sources while caching converted plain text for reuse. Use this skill when reading documents, PDFs, images, or links.

- **Read texts systematically:** Follow these steps when reading a PDF, image, link, or other non-plain-text source:
  1. **Check text cache first:** Inspect the `text-cache/` directory in the agent's home directory to see if its text has already been converted and stored.
     - Example:
       ```txt
       ~/.gemini/text-cache/
       ```
  2. **Cache read texts:** Convert the source into plain text if not already cached, read it, and store the text in the `text-cache/` directory within the agent's home directory.
     - Example:
       ```txt
       ~/.gemini/text-cache/
       ```
- **Report cache locations:** State the file path of each cached plain-text file in the conversation so it is remembered for future tasks.
