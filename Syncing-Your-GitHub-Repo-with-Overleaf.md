# Syncing Your GitHub Repo with Overleaf

This guide shows how to link your GitHub repo **Networks** with your Overleaf project **WhatIsALaborMarket** using Git remotes. Once set up, you can seamlessly edit on GitHub, locally, or in Overleaf—and keep everything in sync.

---

## 1. Big-Picture Overview

- **GitHub “origin”**  
  - URL: `git@github.com:you/Networks.git`  
  - Your canonical source of truth: all `.tex` files, figures, tables, etc.  
- **Overleaf “overleaf” remote**  
  - URL: something like `https://git.overleaf.com/abcdef123456`  
  - Mirrors the same files into your Overleaf project **WhatIsALaborMarket**  
- **Local clone**  
  - You work here. Pull/push to both remotes as needed.

---

## 2. Prerequisites

1. You’ve already created a blank project on Overleaf called **WhatIsALaborMarket**.  
2. You can log in to both GitHub and Overleaf.  
3. You have Git installed locally.

---

## 3. Wiring Up the Remotes

1. **Clone (or `cd` into) your existing GitHub repo**  
   ```bash
   git clone git@github.com:you/Networks.git
   cd Networks
