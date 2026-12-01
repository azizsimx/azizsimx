<!-- ═══════════════════════════════  HEADER  ═══════════════════════════════ -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/aam-dark.svg">
  <img alt="Abdul Aziz Mandal, Computational (Bio)Physical Chemistry: animated banner, a molecule morphing into a network" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://azizsimx.github.io/"><img src="https://img.shields.io/badge/azizsimx.github.io-6A11CB?style=flat-square&logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/abdul-aziz-mandal-804a48206"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://orcid.org/0009-0007-1778-5261"><img src="https://img.shields.io/badge/ORCID-0009--0007--1778--5261-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://scholar.google.com/citations?user=kKbvQUEAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="https://x.com/abdulazizmandal/"><img src="https://img.shields.io/badge/X-@abdulazizmandal-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/PhD%20Fellow-SNBNCBS%2C%20Kolkata-6A11CB?style=flat-square&labelColor=1E1B4B" alt="Senior Research Fellow at SNBNCBS" />
  <img src="https://img.shields.io/badge/Focus-Amyloid%20Aggregation%20%26%20Inhibition-2575FC?style=flat-square&labelColor=1E1B4B" alt="Focus" />
  <img src="https://img.shields.io/badge/INSPIRE-Fellow-4F46E5?style=flat-square&labelColor=1E1B4B" alt="INSPIRE Fellow" />
  <img src="https://komarev.com/ghpvc/?username=azizsimx&style=flat-square&color=2575FC&label=Profile+views" alt="Profile views" />
</p>

</div>

<!-- ═══════════════════════════════  ABOUT  ═══════════════════════════════ -->

## 🧬 About Me

<table>
<tr>
<td width="58%" valign="top">

I'm a **Research Scholar (PhD)** in Computational (Bio)Physical Chemistry at the
**S. N. Bose National Centre for Basic Sciences (SNBNCBS)**, Kolkata.

My research uses **atomistic molecular dynamics** and **statistical mechanics** to understand
molecular aggregation pathways in disease-linked peptide and protein systems, and how
**small organic molecules** and **metal ions** modulate them. I'm expanding toward
**machine-learning potentials** and **enhanced sampling** to reach timescales beyond conventional MD.

</td>
<td width="42%" valign="top">

**🔭 Currently**
- Inhibition of amyloid self-assembly by small molecules
- Free-energy landscapes with Umbrella Sampling & Metadynamics
- ML potentials (DeePMD) for biomolecular systems

**🎓 Education**
- PhD, SNBNCBS / Jadavpur University · 2023–
- M.Sc. Chemistry, University of Calcutta · 2022
- B.Sc. Chemistry (Hons.), Maulana Azad College · 2020

</td>
</tr>
</table>

<!-- ═══════════════════════════════  RESEARCH  ═══════════════════════════════ -->

## 🔬 Research Themes

<table>
<tr>
<td width="33%" valign="top" align="center">
<h3>🧫</h3>
<b>Amyloid Aggregation & Inhibition</b><br/>
<sub>Aggregation pathways of disease-linked peptides and proteins, and their modulation by small molecules and metal ions</sub>
</td>
<td width="33%" valign="top" align="center">
<h3>⛰️</h3>
<b>Enhanced Sampling & Free Energy</b><br/>
<sub>Metadynamics, replica exchange, umbrella sampling and MBAR for free-energy landscapes</sub>
</td>
<td width="33%" valign="top" align="center">
<h3>🤖</h3>
<b>Machine Learning</b><br/>
<sub>ML-based molecular potentials and data-driven approaches for complex biological systems</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top" align="center">
<h3>💧</h3>
<b>Solvation & Hydration</b><br/>
<sub>How water structure and dynamics shape stability, aggregation and molecular recognition</sub>
</td>
<td width="33%" valign="top" align="center">
<h3>💊</h3>
<b>Protein–Ligand Interactions</b><br/>
<sub>Docking, MD and free-energy analysis of inhibitors binding to aggregation-prone biomolecules</sub>
</td>
<td width="33%" valign="top" align="center">
<h3>🌀</h3>
<b>Intrinsically Disordered Proteins</b><br/>
<sub>Conformational ensembles, intermolecular contacts and aggregation propensity of IDPs</sub>
</td>
</tr>
</table>

### Workflow

```mermaid
flowchart LR
    A["🧪 System setup<br/>GROMACS · Packmol"] --> B["🎯 Docking<br/>AutoDock"]
    B --> C["⚙️ All-atom MD<br/>GROMACS · AMBER"]
    C --> D["⛰️ Enhanced sampling<br/>PLUMED · Umbrella Sampling · MetaD"]
    D --> E["📊 Analysis<br/>contacts · PMF · MM-PBSA"]
    E --> F["🤖 ML<br/>DeePMD · models"]
    F -. insight .-> C
```

<!-- ═══════════════════════════════  PUBLICATIONS  ═══════════════════════════════ -->

# =============================================================================
#  Auto-updating Publications for your GitHub profile README
#  ONE FILE: save it in your AzizSimX repo as  .github/workflows/publications.yml
#
#  • Every day it reads your ORCID record, adds details from Crossref
#    (authors, volume, pages, citations) and rewrites the Publications
#    section of README.md as a numbered, colourful list.
#  • First run: it finds your "## 📄 Publications" heading and replaces the
#    hand-written entries under it automatically. Nothing to paste.
#  • Settings (ORCID iD, numbering, colours, corresponding authors) are in
#    the "SETTINGS" block below.
#
#  One-time setup: repo Settings → Actions → General → Workflow permissions
#  → "Read and write permissions" → Save. Then Actions tab →
#  "Update publications" → "Run workflow".
# =============================================================================
name: Update publications

on:
  schedule:
    - cron: "17 1 * * *"      # every day at 06:47 IST
  workflow_dispatch:           # adds a "Run workflow" button in the Actions tab

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Fetch publications from ORCID and rewrite README
        run: |
          python3 - <<'PY'
          import json
          import os
          import re
          import sys
          import urllib.parse
          import urllib.request

          # ============================ SETTINGS — edit these ============================
          ORCID_ID = "0009-0007-1778-5261"
          ME = "Abdul Aziz Mandal"                     # bolded in every author list
          README = "README.md"

          # Corresponding authors (Crossref doesn't record them) → get a * after their name.
          # Key = DOI (lowercase), value = list of names exactly as they appear.
          CORRESPONDING = {
              "10.1021/acs.jpcb.6c03238": ["Ranjit Biswas"],
          }

          # DOIs you never want listed (e.g. a duplicate or a correction notice).
          EXCLUDE_DOIS = []

          # Numbering: "top" → newest paper is 1. "bottom" → oldest paper is 1
          # (newest gets the highest number, so old numbers never change).
          NUMBERING = "top"

          # Colours (hex, no #). Matches the purple/blue gradient used in the README.
          C = {
              "label":    "1E1B4B",   # dark left half of every badge
              "number":   "6A11CB",
              "journal":  "8E2DE2",
              "preprint": "F97316",
              "conf":     "0EA5E9",
              "other":    "64748B",
              "year":     "E11D48",
              "doi":      "2575FC",
              "cites":    "16A34A",
              "first":    "F59E0B",
          }
          # ==============================================================================

          UA = {"User-Agent": f"readme-publications-bot (https://orcid.org/{ORCID_ID})",
                "Accept": "application/json"}
          FIXTURES = os.environ.get("PUBS_FIXTURES")   # local test data folder (testing only)


          def get_json(url):
              if FIXTURES:  # offline testing: read <folder>/<sanitised url>.json
                  name = re.sub(r"[^A-Za-z0-9]+", "_", url)[-120:] + ".json"
                  path = os.path.join(FIXTURES, name)
                  if not os.path.exists(path):
                      raise OSError(f"no fixture {name}")
                  with open(path, encoding="utf-8") as f:
                      return json.load(f)
              req = urllib.request.Request(url, headers=UA)
              with urllib.request.urlopen(req, timeout=30) as r:
                  return json.load(r)


          def val(d, *keys):
              """Safe nested lookup: val(x, 'a', 'b') == x['a']['b'] or None."""
              for k in keys:
                  if not isinstance(d, dict) or d.get(k) is None:
                      return None
                  d = d[k]
              return d


          def badge(label, message, color, link=None, logo=None, style="flat-square"):
              def esc(s):
                  s = str(s).replace("-", "--").replace("_", "__").replace(" ", "_")
                  return urllib.parse.quote(s, safe="_")
              path = f"{esc(label)}-{esc(message)}-{color}" if label else f"{esc(message)}-{color}"
              url = f"https://img.shields.io/badge/{path}?style={style}&labelColor={C['label']}"
              if logo:
                  url += f"&logo={logo}&logoColor=white"
              alt = f"{label}: {message}" if label else str(message)
              img = f'<img src="{url}" alt="{alt}" />'
              return f'<a href="{link}">{img}</a>' if link else img


          def clean(s):
              return re.sub(r"\s+", " ", s or "").strip()


          # ------------------------------------------------------------------ collect data
          def orcid_works():
              data = get_json(f"https://pub.orcid.org/v3.0/{ORCID_ID}/works")
              works = []
              for group in data.get("group", []):
                  summary = (group.get("work-summary") or [{}])[0]
                  ids = val(group, "external-ids", "external-id") or []
                  doi = next((i.get("external-id-value") for i in ids
                              if (i.get("external-id-type") or "").lower() == "doi"), None)
                  date = summary.get("publication-date") or {}
                  works.append({
                      "doi": doi.lower().replace("https://doi.org/", "") if doi else None,
                      "title": clean(val(summary, "title", "title", "value")),
                      "venue": clean(val(summary, "journal-title", "value")),
                      "type": summary.get("type") or "",
                      "date": tuple(int(val(date, k, "value") or 0) for k in ("year", "month", "day")),
                      "url": val(summary, "url", "value"),
                      "authors": [], "first": False,
                      "volume": "", "issue": "", "pages": "", "cites": None,
                  })
              return works


          def add_crossref(w):
              try:
                  m = get_json("https://api.crossref.org/works/" + urllib.parse.quote(w["doi"]))["message"]
              except Exception as e:  # keep the ORCID info if Crossref is unavailable
                  print(f"  Crossref lookup failed for {w['doi']}: {e}")
                  return
              w["title"] = clean((m.get("title") or [w["title"]])[0])
              w["venue"] = clean((m.get("container-title") or [w["venue"]])[0]) or w["venue"]
              w["volume"], w["issue"] = m.get("volume", ""), m.get("issue", "")
              w["pages"] = (m.get("page") or "").replace("-", "–")
              w["cites"] = m.get("is-referenced-by-count")
              parts = (val(m, "published", "date-parts") or val(m, "issued", "date-parts") or [[]])[0]
              if parts and parts[0]:
                  w["date"] = tuple((list(parts) + [0, 0])[:3])
              if m.get("type") == "posted-content":
                  w["type"] = "preprint"
              authors = m.get("author") or []
              w["authors"] = [clean(f"{a.get('given', '')} {a.get('family', '')}") or a.get("name", "")
                              for a in authors]
              if authors and authors[0].get("sequence") == "first" and is_me(w["authors"][0]):
                  w["first"] = True


          def is_me(name):
              norm = lambda s: re.sub(r"[^a-z]", "", s.lower())
              return norm(name) == norm(ME)


          # ------------------------------------------------------------------ render
          TYPE_LABELS = {
              "journal-article": ("Journal Article", "journal"),
              "preprint": ("Preprint", "preprint"),
              "conference-paper": ("Conference Paper", "conf"),
              "conference-poster": ("Poster", "conf"),
              "conference-abstract": ("Conference Abstract", "conf"),
              "book-chapter": ("Book Chapter", "other"),
              "book": ("Book", "other"),
              "review": ("Review", "journal"),
          }


          def render_entry(n, w):
              corr = [c.lower() for c in CORRESPONDING.get(w["doi"] or "", [])]
              names = []
              for a in w["authors"]:
                  star = "\\*" if a.lower() in corr else ""
                  names.append(f"**{a}**{star}" if is_me(a) else f"{a}{star}")
              year = w["date"][0] or ""

              cite = f"*{w['venue']}*" if w["venue"] else ""
              if year:
                  cite += f" **{year}**"
              extra = w["volume"] + (f" ({w['issue']})" if w["issue"] else "")
              if w["pages"]:
                  extra += (", " if extra else "") + w["pages"]
              if extra:
                  cite += f", {extra}"

              kind_label, kind_color = TYPE_LABELS.get(w["type"], (w["type"].replace("-", " ").title() or "Publication", "other"))
              link = f"https://doi.org/{w['doi']}" if w["doi"] else w["url"]
              badges = [badge("", kind_label, C[kind_color])]
              if w["first"]:
                  badges.append(badge("", "★ First Author", C["first"]))
              if year:
                  badges.append(badge("Year", year, C["year"]))
              if w["doi"]:
                  badges.append(badge("DOI", w["doi"], C["doi"], link=link, logo="doi"))
              elif link:
                  badges.append(badge("", "View", C["doi"], link=link))
              if w["cites"] is not None:
                  badges.append(badge("Citations", w["cites"], C["cites"]))

              lines = [badge("No.", f"{n:02d}", C["number"], style="for-the-badge"),
                       f"**{w['title']}**"]
              if names:
                  lines.append(", ".join(names))
              if cite:
                  lines.append(cite)
              lines.append(" ".join(badges))
              return "\n".join(f"> {line}<br/>" if i < len(lines) - 1 else f"> {line}"
                               for i, line in enumerate(lines))


          def render(works):
              total_cites = sum(w["cites"] or 0 for w in works)
              header = " ".join([
                  badge("Publications", len(works), C["number"], style="for-the-badge"),
                  badge("Citations", total_cites, C["cites"], style="for-the-badge"),
                  badge("", "Auto-synced from ORCID", "A6CE39", link=f"https://orcid.org/{ORCID_ID}",
                        logo="orcid", style="for-the-badge"),
              ])
              total = len(works)
              entries = [render_entry(i + 1 if NUMBERING == "top" else total - i, w)
                         for i, w in enumerate(works)]
              return f'<p align="left">{header}</p>\n\n' + "\n\n".join(entries)


          # ------------------------------------------------------------------ main
          def main():
              try:
                  works = orcid_works()
              except Exception as e:
                  sys.exit(f"Could not read ORCID ({e}); README left unchanged.")
              seen, unique = set(), []
              for w in works:
                  key = w["doi"] or w["title"].lower()
                  if key in seen or (w["doi"] and w["doi"] in [d.lower() for d in EXCLUDE_DOIS]):
                      continue
                  seen.add(key)
                  unique.append(w)
              if not unique:
                  sys.exit("ORCID returned no works; README left unchanged (safety check).")

              for w in unique:
                  if w["doi"]:
                      print(f"Fetching details: {w['doi']}")
                      add_crossref(w)
              unique.sort(key=lambda w: w["date"], reverse=True)

              with open(README, encoding="utf-8") as f:
                  text = f.read()
              start, end = "<!-- PUBLICATIONS:START -->", "<!-- PUBLICATIONS:END -->"
              if start not in text or end not in text:
                  # First run: put the markers under the "Publications" heading, replacing the
                  # hand-written quote block (lines starting with ">") that follows it.
                  lines = text.split("\n")
                  h = next((i for i, l in enumerate(lines)
                            if re.match(r"^#{1,6}\s.*publications", l, re.I)), None)
                  if h is None:
                      sys.exit(f"No '## Publications' heading found in {README}. "
                               f"Add one (or the markers {start} / {end}) where the list should go.")
                  j = h + 1
                  while j < len(lines) and (not lines[j].strip() or lines[j].lstrip().startswith(">")):
                      j += 1
                  lines[h + 1:j] = ["", start, end, ""]
                  text = "\n".join(lines)
              block = f"{start}\n{render(unique)}\n{end}"
              new = re.sub(re.escape(start) + r".*?" + re.escape(end), lambda _: block, text, flags=re.S)
              with open(README, encoding="utf-8") as f:
                  original = f.read()
              if new != original:
                  with open(README, "w", encoding="utf-8") as f:
                      f.write(new)
                  print(f"README updated with {len(unique)} publication(s).")
              else:
                  print("No changes.")


          if __name__ == "__main__":
              main()
          PY

      - name: Commit if anything changed
        run: |
          if git diff --quiet README.md; then
            echo "Publications already up to date."
          else
            git config user.name  "github-actions[bot]"
            git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
            git add README.md
            git commit -m "📄 Update publications from ORCID"
            git push
          fi
### 🎤 Talks & Posters

| Date | Event | Type |
| :-- | :-- | :-- |
| Oct 2026 | Frontiers of Physical Chemistry (FPC 2026), SNBNCBS · [poster](https://azizsimx.github.io/AAM_FPC2026.pdf) | Poster |
| Sep 2026 | Frontier Research in Basic Sciences & Development of Advanced Technologies in India, IEM Gurukul · [poster](https://azizsimx.github.io/AAM_A0_Bengali_TRP_Poster.pdf) | Poster · 🏆 **Best Poster Award** |
| Mar 2026 | BOSE FEST 2026, SNBNCBS: *Tannic acid-mediated inhibition of tryptophan amyloid aggregation* | Oral |

### 🏅 Honours

- 🏆 **Best Poster Award** — Frontier Research in Basic Sciences, IEM Gurukul Campus (2026)
- 🎓 **INSPIRE Fellowship (JRF)** — for doctoral research at SNBNCBS (2023)
- ⭐ **INSPIRE Scholarship** — top 1% in the Higher Secondary Examination, West Bengal (2017)

<!-- ═══════════════════════════════  PROJECTS  ═══════════════════════════════ -->

## 🚀 Software I Built

| App | What it does | Try it |
| :-- | :-- | :-- |
| **VAMD** | Visual Analysis of Molecular Dynamics: a lightweight browser-based structure & trajectory viewer | [Open ↗](https://azizsimx.github.io/vamd.html) |
| **Figure Palette Lab** | Accessible, publication-ready colour palettes for scientific figures | [Open ↗](https://azizsimx.github.io/Palette_Lab.html) |
| **VIBGYOR Color Studio** | Explore, create and manage colour schemes in the browser | [Open ↗](https://azizsimx.github.io/VIBGYOR.html) |
| **[azizsimx.github.io](https://azizsimx.github.io/)** | My research website: publications, tools and curated MD tutorials | [Visit ↗](https://azizsimx.github.io/) |

<!-- ═══════════════════════════════  TECH STACK  ═══════════════════════════════ -->

## 🛠️ Tech Stack

**⚙️ Simulation and sampling**

![GROMACS](https://img.shields.io/badge/GROMACS-1F6FB2?style=flat-square)
![AMBER](https://img.shields.io/badge/AMBER-B71C1C?style=flat-square)
![PLUMED](https://img.shields.io/badge/PLUMED-E65100?style=flat-square)
![Packmol](https://img.shields.io/badge/Packmol-5D4037?style=flat-square)
![gmx_MMPBSA](https://img.shields.io/badge/gmx__MMPBSA-0E7490?style=flat-square)

**🔍 Analysis and visualization**

![MDAnalysis](https://img.shields.io/badge/MDAnalysis-F57C00?style=flat-square)
![VMD](https://img.shields.io/badge/VMD-4B8BBE?style=flat-square)
![PyMOL](https://img.shields.io/badge/PyMOL-00897B?style=flat-square)
![ChimeraX](https://img.shields.io/badge/ChimeraX-6A1B9A?style=flat-square)

**🤖 Scientific computing**

![HPC / SLURM](https://img.shields.io/badge/HPC%20%2F%20SLURM-444444?style=flat-square&logo=linux&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white)

**💻 Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Julia](https://img.shields.io/badge/Julia-9558B2?style=flat-square&logo=julia&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![HTML / JS](https://img.shields.io/badge/HTML%20%2F%20JS-E34F26?style=flat-square&logo=html5&logoColor=white)

**🧰 Operating Systems & Scientific Workflow**

![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
![Microsoft Office](https://img.shields.io/badge/Microsoft_Office-D83B01?style=flat-square&logo=microsoftoffice&logoColor=white)

---

<!-- ═══════════════════════════════  GITHUB STATS  ═══════════════════════════════ -->
<!-- These read your PUBLIC activity: your profile must not be set to private -->
<div align="center">

<img src="https://streak-stats.demolab.com/?user=azizsimx&theme=transparent&hide_border=true&ring=6A11CB&fire=2575FC&currStreakLabel=2575FC&sideLabels=6A11CB&currStreakNum=2575FC&sideNums=6A11CB&dates=8B8B9E" alt="GitHub streak" width="560" />

<img src="https://ghchart.rshah.org/2575FC/azizsimx" alt="Contribution calendar" width="100%" />

</div>

---

<!-- ═══════════════════════════════  REPOSITORIES  ═══════════════════════════════ -->

## 📦 Open-Source Repositories

| Repository | What's inside | Language |
| :-- | :-- | :-- |
| **[Simulation_Methods](https://github.com/azizsimx/Simulation_Methods)** | Advanced numerical methods and simulations | `Jupyter Notebook` |
| **[IDP_pdb](https://github.com/azizsimx/IDP_pdb)** | Structures and notebooks for intrinsically disordered proteins | `Jupyter Notebook` |
| **[Quantum-Computing-Qiskit](https://github.com/azizsimx/Quantum-Computing-Qiskit)** | M.Sc. project: *Quantum Cryptography — An IBMQ Experience* | `Qiskit` `Python` |
| **[Python_Tutorial](https://github.com/azizsimx/Python_Tutorial)** | Python from scratch to advanced, for students starting out | `Jupyter Notebook` |

<div align="center"><a href="https://github.com/azizsimx?tab=repositories"><img src="https://img.shields.io/badge/View%20all%20repositories-6A11CB?style=for-the-badge&logo=github&logoColor=white" alt="View all repositories" /></a></div>

---

<!-- ═══════════════════════════════  CONNECT  ═══════════════════════════════ -->

## 🤝 Connect

<div align="center">

<p><i>Open to research collaborations and discussions on computational biophysical chemistry,<br/>amyloid aggregation, enhanced sampling and ML for molecular systems.</i></p>

<a href="mailto:abdulazizcaluniv@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://azizsimx.github.io/"><img src="https://img.shields.io/badge/Website-2575FC?style=for-the-badge&logo=githubpages&logoColor=white" alt="Website" /></a>
<a href="https://scholar.google.com/citations?user=kKbvQUEAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar" /></a>
<a href="https://orcid.org/0009-0007-1778-5261"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
<br/>
<a href="https://www.researchgate.net/profile/Abdul-Mandal"><img src="https://img.shields.io/badge/ResearchGate-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white" alt="ResearchGate" /></a>
<a href="https://www.linkedin.com/in/abdul-aziz-mandal-804a48206"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://x.com/abdulazizmandal/"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>

</div>

<!-- ═══════════════════════════════  SNAKE  ═══════════════════════════════ -->
<!-- Drawn by .github/workflows/snake.yml into the "output" branch -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/azizsimx/azizsimx/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/azizsimx/azizsimx/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/azizsimx/azizsimx/output/github-snake.svg" alt="Snake eating my contribution graph" />
</picture>

</div>

<!-- ═══════════════════════════════  FOOTER  ═══════════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2575FC,100:6A11CB&height=120&section=footer&text=Simulate%20%E2%80%A2%20Understand%20%E2%80%A2%20Design&fontSize=20&fontColor=FFFFFF&fontAlignY=70" width="100%" alt="" />

