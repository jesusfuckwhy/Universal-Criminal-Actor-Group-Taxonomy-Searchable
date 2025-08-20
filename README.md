# UCRG – Unified Criminal Group Taxonomy

This project provides an open-source lookup table of known **cybercriminal actor groups**, including ransomware gangs, financially motivated APTs, phishing syndicates, and botnet operators.

It is designed to mirror the structure and usability of the MITRE ATT&CK APT taxonomy, with aliases and references mapped across vendors.

---

Contents

- `criminal-actors.json`  
  Structured database of 15+ criminal groups in JSON format (fully extensible).

- `index.html`  
  Searchable web interface powered by DataTables to explore the group metadata locally or online.

- `.nojekyll`  
  Ensures compatibility with GitHub Pages (optional but recommended).

- `README.md`  
  You're reading it.

---

Features

- Aliases with direct links to source/vendor references (CISA, CrowdStrike, Mandiant, etc.)
- Group metadata:
  - ID (e.g., CRIM-001)
  - Country
  - Motivation
  - Years active
  - Vendors tracking the actor
  - Rich notes field
- Portable HTML viewer (no server needed if hosted)
- Compatible with GitHub Pages for instant publishing

---

Run Locally

To view the lookup table in your browser:

1. Clone or download this repo
2. Run a simple local web server:
   ```bash
   python3 -m http.server 8080
