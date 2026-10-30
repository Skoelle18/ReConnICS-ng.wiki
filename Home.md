# ReConnICS-ng wiki

The ReConnICS-ng documentation. Start with the README for install and a first run.

- [Troubleshooting](Troubleshooting)
- [Command line](Command-line): build, test, `analyze`, exit codes, identity fields decoded
- [Zeek and ICSNPP](Zeek-and-ICSNPP): native Zeek on Linux, Docker, engine flags
- [Open-source engines](Open-source-engines): tshark, Suricata, nDPI, p0f and the data files
- [Site console](Site-console): serve, ingest API, the screens, lab demo
- [Advisory index](Advisory-index): signed index, verification, matching

Reference:

- [ingest-api.md](ingest-api): authoritative JSON contract
- [architecture.md](architecture): pipeline and modules
- [data-contract.md](data-contract): confidence and evidence mapping
- [limitations.md](limitations): supported vs unsupported
- [ethics.md](ethics): passive-only rules
- [ui-tour.md](ui-tour): screenshot tour of every console screen
- [foss-components.md](foss-components): open-source tools wrapped, licences, what was not adopted
- [Evaluation](https://github.com/Skoelle18/ReConnICS-ng/blob/main/eval/README.md): how detection and identity are measured

This folder is the wiki source; `python3 scripts/publish-wiki.py` publishes it to the [GitHub wiki](https://github.com/Skoelle18/ReConnICS-ng/wiki).
