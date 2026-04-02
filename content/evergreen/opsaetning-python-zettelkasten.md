---
title: "Opsætning af Python‑udvikling og Zettelkasten‑workflow i VS Code"
date: 2026-04-02
tags:
  - zettelkasten
  - vscode
  - python
  - wsl
  - foam
  - quartz
  - github
  - workflow
description: "Evergreen-note om opsætning af et integreret udviklings- og videnssystem baseret på WSL, VS Code, Python, Foam og Quartz."
---

# Opsætning af Python‑udvikling og Zettelkasten‑workflow i VS Code

## Kerneidé  
Et effektivt lærings- og udviklingsmiljø kan bygges ved at kombinere **WSL‑Ubuntu**, **VS Code**, **Python**, **GitHub** og en **Zettelkasten‑struktur** baseret på Foam og publiceret via Quartz.  
Dette giver én samlet platform til både programmering, dokumentation og vidensforvaltning.

---

## WSL som udviklingsbase  
- WSL‑Ubuntu giver et stabilt Linux‑miljø til Python‑udvikling.  
- Python installeres direkte i WSL, og projekter køres via virtuelle miljøer.  
- VS Code åbnes i WSL med `code .`, hvilket sikrer korrekt integration og performance.

---

## VS Code som central arbejdsstation  
VS Code fungerer som fælles interface for:
- Python‑udvikling (Python‑ og Pylance‑extensions)  
- Jupyter‑notebooks  
- GitHub‑integration  
- Markdown‑baseret Zettelkasten  
- Foam‑funktioner som backlinks og graph‑view  

Extensions som *Markdown All in One*, *GitLens* og *Foam* styrker workflowet.

---

## Zettelkasten med Foam  
- Foam aktiveres automatisk i en valgt mappe og kræver ikke længere en workspace‑generator.  
- En simpel `.foam/config.json` styrer opsætningen.  
- Noter organiseres i mapper som `inbox/`, `evergreen/`, `literature/` og `projects/`.  
- Templates oprettes manuelt i `templates/`.  
- Wiki‑links `[[note]]` skaber automatisk nye filer og relationer.

---

## Publicering via Quartz  
- Quartz er velegnet til at udgive Zettelkasten som statisk website via GitHub Pages.  
- Markdown‑filer kopieres ind i Quartz’ `content/`‑mappe.  
- GitHub håndterer hosting og opdatering automatisk ved push.

---

## Samlet workflow  
1. Arbejd i WSL‑Ubuntu for Python‑projekter.  
2. Åbn VS Code i projekt‑ eller Zettelkasten‑mappen.  
3. Skriv noter i Foam og kode i Python — alt i samme editor.  
4. Commit og push til GitHub.  
5. Quartz opdaterer automatisk den offentlige vidensbase.

---

## Essensen  
Denne opsætning skaber et **integreret lærings‑ og udviklingsmiljø**, hvor programmering, noter, videnstruktur og publicering foregår i ét samlet flow.  
Det reducerer friktion, øger konsistens og gør det lettere at opbygge en voksende, sammenhængende vidensbase.
