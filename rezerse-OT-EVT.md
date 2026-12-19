# Rešerše literatury: optimální transport a mnohorozměrné extrémní jevy

Podklady pro další práci na téma **optimální transport (OT) pro extrémní pozorování alespoň ve 2D**, včetně plánovaného použití Pythonu (knihovna POT).

Datum: 2026-12-19

## Základní teoretické práce

1. **Bobbia a kol. — [Tails of optimal transport plans for regularly varying probability measures](https://arxiv.org/abs/1811.12061)** (arXiv:1811.12061)
   Nejpřímější teoretický článek: zkoumá, jak se chovají transportní plány v oblasti „tailů" při regulární variaci. Dokazuje existenci „tail limit" transportních map.

2. **Naveau & Segers — [Multivariate extreme value theory](https://arxiv.org/abs/2412.18477)** (arXiv:2412.18477)
   Úvodní expozice mnohorozměrné EVT přes multidimenzionální převýšení nad prahem — dobrý vstup do matematických základů pro 2D a více.

3. **Lambert a kol. — [Multivariate stochastic bias corrections with optimal transport](https://hess.copernicus.org/articles/23/773/2019/)** (HESS, 2019)
   Prakticky orientovaný článek: OT přesouvá „extrémy k extrémům", hranice na hranice — použitelné i pro korekci klimatických modelů.

## Aplikace ve 2D a vícerozměrném kontextu

4. **— [Simulation of Multivariate Extremes: a Wasserstein–Aitchison GAN approach](https://arxiv.org/abs/2504.21438)** (arXiv:2504.21438)
   Generování mnohorozměrných extrémů pomocí WGAN; kód je v Pythonu s knihovnou POT — hodí se pro obojí (rešerše i Python).

5. **— [Clustering extremal dependence structures via Wasserstein distances between angular measures](https://arxiv.org/abs/2610.21931)** (arXiv:2610.21931)
   Shlukování extrémních závislostních struktur pomocí Wassersteinovy vzdálenosti — použitelné pro porovnávání 2D extrémních pozorování.

6. **— [Beyond the Norm: A Survey of Synthetic Data Generation for Rare Events](https://arxiv.org/abs/2506.06380)** (arXiv:2506.06380)
   Přehledový článek o syntetických datech pro vzácné jevy, včetně transportních metrik.

7. **Smith — [Extreme Values](https://rls.sites.oasis.unc.edu/s834-2023/ExtremeValues.pdf)** (přednáškové poznámky)
   Klasický úvod do teorie extrémních hodnot jako pozadí.

Doplňující odkaz z rešerše: **— [Causal Discovery in Multivariate Extremes with a Hydrological Analysis of Swiss Catchments](https://arxiv.org/abs/2405.10371)** (arXiv:2405.10371) — Wassersteinova vzdálenost pro kauzální objevy v mnohorozměrných extrémech (hydrologie).

## Poznámky k Pythonu

- Knihovna **POT (Python Optimal Transport)** pro výpočty OT a Wassersteinovy vzdálenosti.
- Výchozí malý příklad: Wassersteinova vzdálenost mezi dvěma 2D rozděleními.
- Článek arXiv:2504.21438 obsahuje referenční Python kód.

## Další kroky

- Pročíst a shrnout vybrané články (priorita: arXiv:1811.12061, arXiv:2412.18477, arXiv:2504.21438).
- Nainstalovat Python a POT, ověřit první příklad ve 2D.
