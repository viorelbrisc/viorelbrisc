<h1 align="center">Viorel Ciprian Brisc</h1>
<p align="center"><strong>Founder &amp; CEO of <a href="https://www.limit.ro/">LiMiT</a></strong> · Oradea, Romania · Since 2007</p>
<p align="center"><a href="https://www.limit.ro/viorel-brisc.html">Biography</a> · <a href="https://github.com/LiMiT-Technologies">Engineering</a> · <a href="https://www.limit.ro/ecosistem.html">Ecosystem</a> · <a href="mailto:contact@limit.ro">Email</a></p>

## What I build

I founded LiMiT in Oradea in 2007. Today our work spans onchain finance, market research, calculation tools and services for Romanian communities. I’m particularly interested in the point where a person hands a task to software. What did the software understand, which source did it use and how can someone check the result?

| Project | Engineering question | Developer entry points |
| --- | --- | --- |
| [**Bitpont**](https://www.bitpont.com/) | Can an agent distinguish a quote from a signed transaction and verify delivery across networks? | [API](https://www.bitpont.com/developers/) · [MCP endpoints](https://www.bitpont.com/developers/mcp-endpoints/) |
| [**BTCMox**](https://www.btcmox.com/) | Can it distinguish a dated market observation from a calculation based on supplied inputs? | [Research API and MCP](https://www.btcmox.com/api-documentation/) |
| [**FeuTex**](https://feutex.com/) | Can it select a calculator, check its schema and preserve units across a batch of inputs? | [REST API](https://feutex.com/developers/) · [MCP guide](https://feutex.com/developers/mcp/) |

## A small test for an AI assistant

Ask an assistant to estimate the fee for a 140 vB Bitcoin transaction at 8 sat/vB. The arithmetic gives **1,120 sat**. Now remove the fee rate and ask again. A useful answer should explain what information is missing or identify a source and timestamp for the rate it used.

I’ve published [six reproducible test cases](https://github.com/LiMiT-Technologies/.github#readme) for developers who want to compare their own clients. Preview the inputs offline with Python 3.10 or later.

```sh
git clone https://github.com/LiMiT-Technologies/.github.git limit-lab
cd limit-lab
python3 examples/checks.py
```

For onchain applications, start with [Swap](https://www.bitpont.com/swap/networks/) and [Bridge](https://www.bitpont.com/bridge/) for routing, or [Earn](https://www.bitpont.com/earn/) and [Derivatives](https://www.bitpont.com/derivatives/) for position and market research. The [agent benchmark](https://github.com/LiMiT-Technologies/agent-benchmark) explores how to validate a proposed workflow before taking action.

## Technology for local communities

At [Elek](https://www.elek.ro/), we work on practical questions for Romanian households, from comparing energy offers to locating EV chargers and finding electricians. [Aximo](https://www.aximo.ro/) helps people compare vehicle rentals from local owners.

## Work with me

I welcome reproducible bug reports, integration examples and research collaborations. Include the smallest synthetic input that reproduces an issue, the expected result and the client version. Remove credentials and personal information before posting.

[Contact me by email](mailto:contact@limit.ro) · [LiMiT developer documentation](https://www.limit.ro/documentatie/api/)
