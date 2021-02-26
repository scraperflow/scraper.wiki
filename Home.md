Scraper - A Composable Taskflow Framework
=========================================

[![](https://jitpack.io/v/scraperflow/scraper.svg)](https://jitpack.io/#scraperflow/scraper)
![language](https://img.shields.io/badge/language-java11+(JPMS)-blue.svg)
![build](https://img.shields.io/badge/build-gradle-yellowgreen.svg)

![Java CI with Gradle](https://github.com/scraperflow/scraper/workflows/Java%20CI%20with%20Gradle/badge.svg)

Scraper is a framework which enables flow-based programming in a declarative way. 
It is based on two main components: 
the core which translates the declarative description into a format that is understood by
the framework, and the actual nodes which can be composed to construct a workflow.
The workflow specification is statically checked to ensure that the configuration is well-typed against the composition of nodes.


The main goal of this framework is to facilitate reuse of code (nodes) and help
managing control flow of programs in an easy way (control flow graph).

A recent Java version is recommended.

For more information, visit the [quick start guide](Quickstart) if you want to use the framework or the [developer's quick start guide](Developer-Quick-Start) if you want to contribute to the project.

There is also a quick [overview over existing features](Features-Walkthrough).

Links
=========================================

* [Scraper Git](https://git.scraper.server1.link)
* [Scraper Node Documentation](https://docs.scraper.server1.link)
  * The documentation contains **all** nodes, including [extra nodes](https://github.com/scraperflow/scraper-nodes), not only the nodes in the core framework
* [Scraper Wiki](https://wiki.scraper.server1.link)
* [Scraper Releases and Plugins](Releases-and-Plugins)
* [Scraper Editor (prototype, deprecated)](https://editor.scraper.server1.link)


FAQ
=========================================

* Which Java versions are supported?
  * Only Java 11 and higher is supported

Publications
=========================================

* Master's Thesis, Formal Semantics for Composable Workflows for Scraper, Technische Universität Kaiserslautern and Kyoto University, supervised by Dr. rer. nat. Annette Bieniusa (TUK), Prof. Dr. Arnd Peotzsch-Heffter (TUK), Prof. Dr. Atsushi Igarashi (Kyoto University) ([pdf](https://bin.scraper.server1.link/publications/thesis.pdf))

Talks
=========================================
* 04.02.2020 Progress Presentation, Kaiserslautern, TUK ([pdf](https://bin.scraper.server1.link/talks/20200204_kaiserslautern/slides.pdf))
* 17.07.2019 Master's Defense, Kaiserslautern, Technische Universität Kaiserslautern ([pdf](https://bin.scraper.server1.link/talks/20190717_kaiserslautern/))
* 14.05.2019 Kaiserslautern, Technische Universität Kaiserslautern
* 11.12.2018 金沢 (Kanazawa, Japan) ([pdf](https://bin.scraper.server1.link/talks/20181211_kanazawa/))
* 5.11.2018 京都大学　(Kyoto University, Japan)
* Kaiserslautern, Technische Universität Kaiserslautern
