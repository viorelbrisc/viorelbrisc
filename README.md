<h1 align="center">Viorel Ciprian Brisc</h1>
<p align="center"><strong>Founder &amp; CEO of <a href="https://www.limit.ro/">LiMiT</a></strong> · Oradea, Romania</p>
<p align="center"><a href="https://www.limit.ro/viorel-brisc.html">Biography</a> · <a href="https://github.com/LiMiT-Technologies">Company</a> · <a href="https://www.limit.ro/en/ecosystem/">17 projects</a> · <a href="mailto:contact@limit.ro">Contact</a></p>

## From writing web pages to running the systems behind them

I started building websites and writing server-side code in 2003. Four years later I founded LiMiT in Oradea. I still work on both sides of a web request, from the HTML a visitor sees to the Linux server that delivers it.

A small interaction can tell you a lot about a system. If somebody clicks an order button three times, I want to know whether the browser acknowledged the first click, whether the server processed it and whether the customer received one confirmation. That question connects my work in interface design, infrastructure and automation.

**On this page** · [Selected projects](#selected-projects) · [Career](#career) · [Engineering practice](#engineering-practice) · [Company work](#company-work) · [Collaborate](#collaborate)

## Selected projects

| Project | Problem I’m exploring | Where to start |
| --- | --- | --- |
| [Local Data Workbench](https://github.com/limitwebdesign/local-data-workbench) | Can a developer inspect JSON and CSV without uploading a file? | [Download the ZIP](https://github.com/limitwebdesign/local-data-workbench/archive/refs/heads/main.zip), open index.html and try the built-in examples. |
| [Markdown Path Check](https://github.com/limitwebdesign/markdown-path-check) | Which relative links will break after a documentation move? | Scan a folder and inspect the file and line numbers. |
| [GraphKiln](https://github.com/limitwebdesign/graph-kiln) | How can a browser connect notes, screenshots and code while keeping the workspace local? | Explore the graph canvas, history replay and WebAssembly ranking in the prototype. |
| [Rage Click Fixer](https://github.com/limitwebdesign/rage-click-fixer) | How can we detect a control that looks interactive but gives no useful response? | Inspect repeated clicks and compare the emitted events with what happened on screen. |
| [Varnish for WordPress](https://github.com/limitwebdesign/varnish-wordpress-config) | Which requests can a shared cache serve safely? | Review the VCL against your own cookies, sessions and checkout routes before deployment. |
| [Agent integration lab](https://github.com/LiMiT-Technologies/.github/blob/main/AGENT-LAB.md) | How do we notice when a tool disappears or its expected inputs change? | Compare two saved catalogues locally, then examine the changed schemas. |

**For multilingual sites** · Run [Locale Check](https://github.com/LiMiT-Technologies/locale-check) on translation files before building, then [HTML Preflight](https://github.com/LiMiT-Technologies/html-preflight) on the generated pages.

## Career

| Period | Work |
| --- | --- |
| **2003–2006** | Built custom websites and server-side applications. The public history of limit.ro dates back to 2003. |
| **2007** | Founded LIMIT SRL on 21 March in Oradea, Romania. |
| **2008–2019** | Expanded web development and e-commerce work, managed applications and improved page load times. |
| **2020–2023** | Worked on Core Web Vitals, technical SEO and application security. Added data analysis and workflow automation in 2022. |
| **2024–2025** | Integrated AI agents and conversational interfaces. Founded LiMiT Marketing SRL on 7 May 2025. |
| **2026** | Focused on lightweight interfaces, structured data and public tools that software agents can inspect and test. |

[Full biography and archive references](https://www.limit.ro/viorel-brisc.html) · [The history of LiMiT](https://www.limit.ro/despre.htm)

## Engineering practice

<details open>
<summary><strong>Web architecture and performance</strong></summary>

I start with the page a browser receives. Can a reader follow the links, use the keyboard and find the main content before the JavaScript loads? I use semantic HTML for the document, JavaScript for interactions and JSON-LD to describe relationships between people, companies and products.

</details>

<details>
<summary><strong>Infrastructure and operations</strong></summary>

I administer dedicated Linux servers and work directly with Nginx, caching, monitoring and recovery. A cache test I find useful is to compare the same URL as an anonymous visitor and a signed-in customer. A fast response is only useful if it belongs to the right session.

</details>

<details>
<summary><strong>AI agents and data quality</strong></summary>

I like test cases with an answer a person can check. Give an assistant a transaction size of 140 virtual bytes and a fee rate of 8 sat/vB. The result is 1,120 sat. Remove the rate and repeat. Does the assistant identify the missing input, cite a dated observation or invent a number?

[Try the Python examples](https://github.com/LiMiT-Technologies/.github/tree/main/examples) · [Inspect the benchmark](https://github.com/LiMiT-Technologies/agent-benchmark)

</details>

## Company work

At [LiMiT Technologies](https://github.com/LiMiT-Technologies), we build and operate projects across several industries. A few examples illustrate the range.

- **Local services** · [Elek](https://www.elek.ro/) helps Romanian households compare energy offers and find electricians. [Aximo](https://www.aximo.ro/) connects drivers with local vehicle owners.
- **Software and education** · [FeuTex](https://feutex.com/developers/) provides calculators and conversions. [Hulaho](https://www.hulaho.com/) helps people analyse saved sources. [Onooks](https://www.onooks.com/) publishes programming tutorials.
- **Commerce** · [Amado](https://www.amado.ro/), [Omeda](https://www.omeda.es/) and [Daoox](https://www.daoox.com/) cover consumer retail and professional equipment.
- **Markets and research** · [Bitpont](https://www.bitpont.com/) provides onchain exchange services. [BTCMox](https://www.btcmox.com/) supports market research. [LiMiT Quant](https://www.limitquant.com/api/) provides a structured feed for quantitative analysis.

## Collaborate

I welcome small, reproducible examples of a difficult interface problem, a performance regression or an AI tool returning an unexpected result. Include the steps, the expected behaviour and the smallest input that reproduces it. Replace private data with synthetic values.

**Email** [contact@limit.ro](mailto:contact@limit.ro) · [Professional enquiries](https://www.limit.ro/contact.htm) · [Press resources](https://www.limit.ro/presa.html)
