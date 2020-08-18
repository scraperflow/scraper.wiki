# Quickstart

* Use the [latest modular jar release](https://github.com/scraperflow/scraper/releases) or the docker image `albsch/scraper:latest`
* Download desired [plugin releases](https://github.com/scraperflow/scraper-plugins) and additional [node implementations](https://github.com/scraperflow/scraper-nodes)
* Use the [documentation](docs.scraper.server1.link/) of the official nodes for usage


# Quick Example - Github Stars

Extract stars from raw HTML data periodically.

```
name: ghstars
graphs:
  start:
    - { type: HttpRequestNode, url: "https://github.com/scraperflow/scraper", holdOnReservation: 5000, put: response }
    - type: RegexNode 
      regex: "\\<a.*?stargazers.*?\\>\\s.*?(\\d)+" 
      content: "{response}"
      groups: { stars: 1 }
      output: output
    - { type: EchoNode, log: "Got {{{output}}[0]@stars} stars", goTo: start }
```
Used nodes: [HttpRequestNode](https://scraper.server1.link/?q=docs#HttpRequestNode), [RegexNode](https://scraper.server1.link/?q=docs#RegexNode), [EchoNode](https://scraper.server1.link/?q=docs#EchoNode)

Save this content into `ghstars.yf` file and execute scraper in a directory only containing `ghstars.yf`:

      docker run -v "$PWD":/rt/ --rm albsch/scraper:latest

or use the supplied run script with the modular jar release.

This job will crash once the API of Github changes. Furthermore, it crashes on unexpected environment effects (e.g. internet outage)

Possible improvements:
* Use [WriteLineToFileNode](https://scraper.server1.link/?q=docs#WriteLineToFileNode) to archive data persistently
* Use another [HttpRequestNode](https://scraper.server1.link/?q=docs#HttpRequestNode) to generate a call to another micro service
* Use [PeriodicNode](https://scraper.server1.link/?q=docs#PeriodicNode) which uses `dispatched` arrows to not crash on non-API errors