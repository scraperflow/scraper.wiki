1. Download the [latest release](https://github.com/scraperflow/scraper-docgen/releases)
2. Execute the script while pointing to the directories containing scraper nodes. It will filter all valid nodes and generate the static html file.

Example:

`scraper-docgen doc.html scraper/ scraper-nodes/ scraper-custom/`

Will try to find all nodes in the three directories provided and write a documentation to `doc.html` relative to the working directory.
  