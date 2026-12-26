<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Curiosity Is All You Need, by AIAYN-creator. Chemistry and mathematics undergraduate who builds tools for the lab.">
</picture>

<p align="center"><b>Abstract</b></p>

I study chemistry and mathematics, and write software for the parts of science nobody bothers to automate: setting up and reading quantum chemistry calculations, turning raw lab data into figures, chasing references through the literature, cleaning up handwritten notes. Lately it has spilled off the screen, into firmware and CAD for a lab robot, and into proofs: hunting counterexamples to graph-theory conjectures and checking them in Lean 4. A lot of it is built together with AI agents, and a lot of it is about the same question: how to let an agent do real work while a human still decides what gets through.

**Keywords:** computational chemistry · lab automation · robotics · human-in-the-loop agents · formal verification · local-first software

## 1. Results

Each project is an element, grouped by family. Click one to open it.

<p align="center">
<a href="https://github.com/AIAYN-creator/Computational-Chemistry"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/cc-dark.svg"><img src="assets/tiles/cc-light.svg" width="150" alt="Cc: Computational Chemistry, Gaussian and Bash"></picture></a>
<a href="https://github.com/AIAYN-creator/Lab-Harness"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/lh-dark.svg"><img src="assets/tiles/lh-light.svg" width="150" alt="Lh: LabHarness, lab data to PDF"></picture></a>
<a href="https://github.com/AIAYN-creator/Bib-Expres"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/bx-dark.svg"><img src="assets/tiles/bx-light.svg" width="150" alt="Bx: Bib-Exprés, citation snowballing"></picture></a>
<a href="https://github.com/AIAYN-creator/Apuntes.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/ap-dark.svg"><img src="assets/tiles/ap-light.svg" width="150" alt="Ap: Apuntes.md, handwritten notes to Obsidian"></picture></a>
</p>

<p align="center">
<a href="https://github.com/AIAYN-creator/brightpoint"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/bp-dark.svg"><img src="assets/tiles/bp-light.svg" width="150" alt="Bp: Brightpoint, LLM-driven lab robotics"></picture></a>
<a href="https://github.com/AIAYN-creator/Histos"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/hs-dark.svg"><img src="assets/tiles/hs-light.svg" width="150" alt="Hs: Histos, human-AI task board"></picture></a>
<a href="https://github.com/AIAYN-creator/Ego-Audit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/ea-dark.svg"><img src="assets/tiles/ea-light.svg" width="150" alt="Ea: Ego Audit, honest backtests for trading bots"></picture></a>
</p>

<p align="center">
<a href="https://github.com/AIAYN-creator/graffiti-counterexamples"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/gf-dark.svg"><img src="assets/tiles/gf-light.svg" width="150" alt="Gf: Graffiti, graph-theory conjectures refuted and closed, checked in Lean 4 and Mathlib"></picture></a>
</p>

<p align="center">
<a href="https://github.com/AIAYN-creator/lumen-tv"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/lu-dark.svg"><img src="assets/tiles/lu-light.svg" width="150" alt="Lu: Lumen TV, a 2009 TV reborn"></picture></a>
<a href="https://github.com/AIAYN-creator/Recetas-"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/rc-dark.svg"><img src="assets/tiles/rc-light.svg" width="150" alt="Rc: Recetas, recipes as Gantt charts"></picture></a>
<a href="https://github.com/AIAYN-creator/Mi-Filmo"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/mf-dark.svg"><img src="assets/tiles/mf-light.svg" width="150" alt="Mf: Mi Filmo, a film diary stored in git"></picture></a>
<a href="https://github.com/AIAYN-creator/E1vsE2"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tiles/ev-dark.svg"><img src="assets/tiles/ev-light.svg" width="150" alt="Ev: E1vsE2, which platform the next tram leaves from, live"></picture></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/legend-dark.svg">
  <img src="assets/legend-light.svg" width="100%" alt="Legend: teal is chemistry and the lab, purple is human-in-the-loop AI, gold is mathematics, coral is side quests. Top left of each tile is the atomic number, top right the number of commits.">
</picture>

## 2. Selected findings

One number per finding, with the claim it supports. Every card links to the evidence.

<p align="center">
<a href="https://github.com/AIAYN-creator/Computational-Chemistry/tree/main/sessions/02-hartree-fock"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/rhf-dark.svg"><img src="assets/findings/rhf-light.svg" width="49%" alt="Computational Chemistry · Hartree-Fock: 7.6 eV. Restricted Hartree-Fock cannot break a bond: the error left at dissociation of H₂."></picture></a>
<a href="https://github.com/AIAYN-creator/Computational-Chemistry/tree/main/sessions/07-solvent-effects/report"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/onsager-dark.svg"><img src="assets/findings/onsager-light.svg" width="49%" alt="Computational Chemistry · solvent effects: R² 0.98. The saturation against ε is real and belongs to the dielectric; against the Onsager function f(ε) every quantity is a line that predicts new solvents."></picture></a>
<a href="https://github.com/AIAYN-creator/Computational-Chemistry/tree/main/sessions/08-molecular-dynamics/report"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/ubiquitin-dark.svg"><img src="assets/findings/ubiquitin-light.svg" width="49%" alt="Computational Chemistry · molecular dynamics: r 0.82 → 0.39. Ubiquitin's flexibility from MD against its crystal B factors; six tail residues set the correlation."></picture></a>
<a href="https://github.com/AIAYN-creator/Computational-Chemistry/tree/main/sessions/08-molecular-dynamics/ex1-water"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/canonical-dark.svg"><img src="assets/findings/canonical-light.svg" width="49%" alt="Computational Chemistry · liquid water: 1.411 % against 1.414 %. The temperature fluctuation of 1111 waters, as the canonical ensemble predicts from N alone."></picture></a>
<a href="https://github.com/AIAYN-creator/Computational-Chemistry/tree/main/sessions/09-final-exercise"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/dielsalder-dark.svg"><img src="assets/findings/dielsalder-light.svg" width="49%" alt="Computational Chemistry · final exercise: 110 years against 72 h. B3LYP's half-life for a slow Diels–Alder in benzene; the flask needs three days, and dispersion is what B3LYP misses."></picture></a>
<a href="https://github.com/AIAYN-creator/Computational-Chemistry/tree/main/sessions/09-final-exercise#beyond-the-presentation-the-regioselectivity"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/regio-dark.svg"><img src="assets/findings/regio-light.svg" width="49%" alt="Computational Chemistry · regioselectivity: 4.4 kJ/mol. Wrong by 33 kJ/mol in the barrier, by 4.4 in the selectivity: differences at the same level are far more reliable."></picture></a>
<a href="https://github.com/AIAYN-creator/Lab-Harness#how-fast-is-it"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/labharness-dark.svg"><img src="assets/findings/labharness-light.svg" width="49%" alt="LabHarness · data to paper: 1.3 s. From a CSV to a figure in the PDF. Change a measurement and the fit and the text follow."></picture></a>
<a href="https://github.com/AIAYN-creator/Bib-Expres#performance"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/bibexpres-dark.svg"><img src="assets/findings/bibexpres-light.svg" width="49%" alt="Bib-Exprés · literature search: 9.9 % → 24 %. Share of three published reviews' references found in the top 200, from v2 to v3."></picture></a>
<a href="https://github.com/AIAYN-creator/brightpoint/tree/main/firmware"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/brightpoint-dark.svg"><img src="assets/findings/brightpoint-light.svg" width="49%" alt="Brightpoint · safety firmware: 21 / 21. Faults injected one at a time into the firmware; the tests catch every one, in CI."></picture></a>
<a href="https://github.com/AIAYN-creator/Histos/blob/main/docs/usage.md#yolo-mode"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/histos-dark.svg"><img src="assets/findings/histos-light.svg" width="49%" alt="Histos 4.0 · human-AI task board: yolo mode. Agents build and review the whole backlog on their own branch until a token budget runs out; you read what they did and open one pull request."></picture></a>
<a href="https://github.com/AIAYN-creator/Apuntes.md/tree/main/docs/galeria"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/apuntes-dark.svg"><img src="assets/findings/apuntes-light.svg" width="49%" alt="Apuntes.md · handwritten notes: 0 words invented. Eleven pages of biochemistry notes to Markdown, checked word by word."></picture></a>
<a href="https://github.com/AIAYN-creator/Ego-Audit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/egoaudit-dark.svg"><img src="assets/findings/egoaudit-light.svg" width="49%" alt="Ego Audit · SPY, 2022–2024: +14.1 % → +5.3 %. A 20-day moving average after fees and slippage. Buy-and-hold made +19.2 %."></picture></a>
<a href="https://github.com/AIAYN-creator/graffiti-counterexamples/blob/main/lean_spectral/LeanSpectral/Spectral/Brouwer_DQ_Tadpole33.lean"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/graffiti-dark.svg"><img src="assets/findings/graffiti-light.svg" width="49%" alt="Graffiti · Lean 4 + Mathlib: 42.48 > 41. Six vertices break a 2021 spectral conjecture on graphs, proved end to end in Lean with Ky Fan's principle included."></picture></a>
<a href="https://github.com/AIAYN-creator/graffiti-counterexamples/#computationally-closed-c--highs-milp--cadical-sat"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/brouwer-dark.svg"><img src="assets/findings/brouwer-light.svg" width="49%" alt="Graffiti · Brouwer-type bound, diameter 4: n ≥ 226 → n ≥ 3. The literature proved it from 226 vertices up; exhaustive search, MILP and SAT close every smaller order."></picture></a>
<a href="https://github.com/AIAYN-creator/lumen-tv"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/lumen-dark.svg"><img src="assets/findings/lumen-light.svg" width="49%" alt="Lumen TV · one Sunday: 2009. A TV with nothing smart in it, turned into a home dashboard with a phone remote."></picture></a>
<a href="https://github.com/AIAYN-creator/E1vsE2/blob/main/docs/en/how-it-works.md#going-easy-on-metrovalencia"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/e1vse2-dark.svg"><img src="assets/findings/e1vse2-light.svg" width="49%" alt="E1vsE2 · tram platforms: 1 request every 20 s. Two platforms, one display that cannot see the other; it says where the next tram leaves, asking once however many people use it."></picture></a>
</p>

## 3. Peer review

First pull request merged into someone else's repository, on 24 December 2026: an entry for a [community catalogue of public data sources](https://github.com/BquantFinance/Administracion-fuentes-publicas), written for developers and AI agents. It documents how to query one open-data portal and the traps that change the numbers, each checked with real calls.

<p align="center">
<a href="https://github.com/BquantFinance/Administracion-fuentes-publicas/pull/18"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings/upstream-dark.svg"><img src="assets/findings/upstream-light.svg" width="49%" alt="Merged upstream · open public data: 2000 of 4929. What a public map server returns if you ask once, with no error; the entry gives the three requests that get it all."></picture></a>
</p>

## 4. Methods

Python, TypeScript, Svelte, C++, Kotlin, Java, LaTeX, Bash, Lean 4 for the proofs, and Gaussian for the quantum chemistry.

The language is rarely the hard part any more: an agent can write in almost any of them [1]. The scarce part is judgement. Choosing the question, knowing what a right answer looks like before it arrives, building the check that catches a wrong one, and deciding what ships. That part stays human.

## References

[1] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, Ł. Kaiser, I. Polosukhin. *Attention Is All You Need.* NeurIPS 2017. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)

<sub>The handle comes from here. A title that sounded like a joke in 2017 turned out to be a forecast.</sub>

---

<sub>Received 2026 · Revised continuously · Accepted: pending peer review</sub>
