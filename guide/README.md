# Handling Crosswalks in Panel Data: A District Split Example

Ariel Toar Willem Massie, 26 December 2026

*This is the web version of the guide. It is also available as a [PDF](crosswalk_guide.pdf) and in [LaTeX](crosswalk_guide.tex).*

**Contents**

1. [Introduction](#1-introduction)
2. [The problem](#2-the-problem)
3. [Four options](#3-four-options)
4. [Comparing the options](#4-comparing-the-options)
5. [Resources for Indonesia](#5-resources-for-indonesia)
6. [References](#references)

## 1. Introduction

I wrote this guide because I had a hard time finding resources on how to handle a crosswalk, a table that links administrative units whose boundaries change over time. Finding the crosswalk itself was straightforward, but I did not understand what to do with it or what the options were. I gathered what is here from discussions with several people, and I hope it gives others facing the same problem a useful starting point.

The guide uses a small example of a district split to walk through four ways of handling the data, then compares their advantages and disadvantages. The same options apply to other cases where the units in a panel change over time.

## 2. The problem

Suppose we want to collect electrification rates for Indonesian districts (*kabupaten/kota*) in 2010 and 2020. Between those two years, district A1 was split into A1, A2, and A3, a process known in Indonesia as *pemekaran*. District B1 did not change (Figure 1).

![Two maps. In 2010, district A1 is one large area next to B1. In 2020, the same area is divided into A1, A2, and A3, while B1 is unchanged.](district_split.png)

**Figure 1: Districts before and after the split.** The thick blue outline is the 2010 boundary of A1.

A1 has the same name in both years, but it covers a different area. There are at least four ways to handle this in a study. All numbers in this guide are made up for illustration. The electrification rate is

```
elec_rate = hh_elec / (hh_elec + hh_noelec)
```

where `hh_elec` is the number of households with electricity and `hh_noelec` is the number without.

## 3. Four options

### Option 1: Leave the data as they are

We use the data unchanged. A2 and A3 first appear in 2020.

**Table 1: Data under Option 1**

| `district` | `year` | `elec_rate` | `hh_elec` | `hh_noelec` |
|:---|:---:|---:|---:|---:|
| A1 | 2010 | 0.667 | 160 | 80 |
| A1 | 2020 | 0.833 | 80 | 16 |
| A2 | 2020 | 0.600 | 72 | 48 |
| A3 | 2020 | 0.750 | 75 | 25 |
| B1 | 2010 | 0.889 | 72 | 9 |
| B1 | 2020 | 0.910 | 91 | 9 |

**Papers that use this approach:** Sjahrir et al. (2014), as a baseline model.

### Option 2: Keep only districts that appear in every year

We drop any district that is missing in at least one year, so A2 and A3 leave the sample. In long format, the data look like this.

**Table 2: Data under Option 2**

| `district` | `year` | `elec_rate` | `hh_elec` | `hh_noelec` |
|:---|:---:|---:|---:|---:|
| A1 | 2010 | 0.667 | 160 | 80 |
| A1 | 2020 | 0.833 | 80 | 16 |
| B1 | 2010 | 0.889 | 72 | 9 |
| B1 | 2020 | 0.910 | 91 | 9 |

A stricter version of this option drops A1 as well, leaving only districts that never split (here, B1). This is useful when the split itself could confound the results, for example by changing local political dynamics (Martinez-Bravo et al., 2017). It also removes the artificial change in A1, but the sample is smaller and the remaining districts may differ from those that split.

**Papers that use this approach:** Martinez-Bravo et al. (2017), using the stricter version.

### Option 3: Trace districts back to their 2010 boundaries

We assign each 2020 district to the 2010 district it came from, then recalculate the electrification rate. This requires a crosswalk that maps the 2020 districts to the 2010 districts.

**Table 3: Crosswalk from 2020 districts to 2010 districts**

| `district_2020` | `district_2010` |
|:---:|:---:|
| A1 | A1 |
| A2 | A1 |
| A3 | A1 |
| B1 | B1 |

A2 and A3 become part of A1 again. We add up the households in all three districts and compute the 2020 rate for A1:

```math
\frac{\text{households with electricity in A1, A2, and A3}}{\text{all households in A1, A2, and A3}} = \frac{80 + 72 + 75}{(80 + 72 + 75) + (16 + 48 + 25)} = \frac{227}{316} \approx 0.718
```

This gives 227 households with electricity and 316 − 227 = 89 without.

**Table 4: Data under Option 3 (combined row in bold)**

| `district` | `year` | `elec_rate` | `hh_elec` | `hh_noelec` |
|:---|:---:|---:|---:|---:|
| A1 | 2010 | 0.667 | 160 | 80 |
| **A1** | **2020** | **0.718** | **227** | **89** |
| B1 | 2010 | 0.889 | 72 | 9 |
| B1 | 2020 | 0.910 | 91 | 9 |

Under Options 1 and 2, electrification in A1 appears to rise from 0.667 to 0.833. Once both years cover the same area, it rises only to 0.718.

**Papers that use this approach:** Brehm et al. (2026), Cassidy and Velayudhan (2026), and Pasaribu (2020).

### Option 4: Leave the data as they are and add a dummy

The data are the same as in Option 1, with an extra dummy variable, `post_split`, included as a control. It switches from 0 to 1 once a district has been split.

**Table 5: Data under Option 4 (row with `post_split` = 1 in bold)**

| `district` | `year` | `elec_rate` | `hh_elec` | `hh_noelec` | `post_split` |
|:---|:---:|---:|---:|---:|:---:|
| A1 | 2010 | 0.667 | 160 | 80 | 0 |
| **A1** | **2020** | **0.833** | **80** | **16** | **1** |
| A2 | 2020 | 0.600 | 72 | 48 | 0 |
| A3 | 2020 | 0.750 | 75 | 25 | 0 |
| B1 | 2010 | 0.889 | 72 | 9 | 0 |
| B1 | 2020 | 0.910 | 91 | 9 | 0 |

Note that `post_split` = 1 marks the **original district that was split, not the new districts created by the split**. A1 therefore gets 0 in 2010 and 1 in 2020, while A2 and A3 get 0. The timing matters: a dummy equal to 1 for A1 in both years would not capture the change caused by the split, and district fixed effects would absorb it entirely.

If districts split in different years and the effects differ, a single dummy with fixed effects can give misleading estimates (Cassidy & Velayudhan, 2026).

**Papers that use this approach:** Cassidy (2025), with current and lagged dummies for parent and child districts, and Sjahrir et al. (2014), with dummies for the years before and after a split.

## 4. Comparing the options

**Table 6: Advantages and disadvantages of each option**

| Option | Advantages | Disadvantages |
|:---|:---|:---|
| **1. Leave as is** | • Practical | • Districts that were split show large artificial changes. A1 falls from 240 households in 2010 to 96 in 2020.<br>• The effect is large for variables measured as totals, such as gross regional domestic product (GRDP). It may be smaller for proportions, such as the electrification rate.<br>• The panel is unbalanced |
| **2. Keep only districts present in every year** | • Practical<br>• The panel is balanced | • Fewer units<br>• Split districts still show the artificial changes described under Option 1, unless they are dropped too |
| **3. Trace back to 2010 boundaries** | • The panel is balanced<br>• Reflects actual conditions, because the same area is compared over time | • Less practical: district names must be traced back and the data cleaned again<br>• Fewer units, limited to those in the first year. In this example only two remain, as in 2010. |
| **4. Leave as is and add a dummy** | • Practical<br>• Only requires identifying which districts were split and when, then creating the dummy, with no further cleaning | • Can address the problem in Option 1 econometrically, since the dummy absorbs the average change after a split, but the data still do not reflect actual conditions<br>• Assumes every split has the same effect. If A1 is split into three, its GRDP is divided by roughly three. If another district, C1, is split into five, its GRDP is divided by roughly five. This approach treats the two effects as equal. |

## 5. Resources for Indonesia

### Crosswalks

Traviss Cassidy (University of Alabama) shares an excellent set of [Indonesian crosswalks](https://traviss-cassidy.com/code.html). They link villages across waves of the village census (PODES) from 1993 to 2025 and come with Stata do-files. The Dropbox folder linked on that page, under "Merging Earlier PODES Waves", also contains district-level crosswalks, including a concordance with the area codes used in the World Bank's INDO-DAPOER database (see [Other district-level data](#other-district-level-data)). Users are asked to cite Cassidy et al. (2026) for the main PODES files (2005–2025) and Cassidy (2025) for the Dropbox folder.

### Area codes

Statistics Indonesia (BPS) and the Ministry of Home Affairs (Kemendagri) use different area codes, so merging data from the two sources requires a bridge between them. BPS provides a [search tool](https://sig.bps.go.id/kode-relasi) for this, by period (Badan Pusat Statistik [BPS], n.d.).

I have compiled the 2024 BPS area codes from this site into CSV files, from provinces down to villages. They are in the [`data`](../data/) folder. The files include Kemendagri codes for provinces only; for lower levels, please use the BPS site.

### District-level GRDP

Both datasets below already use constant district boundaries, as in Option 3.

- **[Subnational GDP for Indonesia, 1996–2025](https://purr.purdue.edu/publications/5221/1)** (Johan & Hillberry, 2026). Nominal, real, and per-capita GRDP, harmonized to 2000 district boundaries (2024–2025 are provisional). The unharmonized data and the crosswalks are included.
- **[Indonesian District GDP, 1993–2013](https://traviss-cassidy.com/data.html)** (Brehm et al., 2026). Nominal and real GRDP, in total and excluding oil and gas, aggregated to 1993 district borders.

### Other district-level data

- **[Business Economic Sustainability Tracker (BEST)](http://best.lpem.org/?id=93)** (LPEM FEB UI, n.d.). Indicators for Indonesian regions, including data processed with a crosswalk to account for changes in province and district boundaries.
- **[Indonesia Database for Policy and Economic Research (INDO-DAPOER)](https://databank.worldbank.org/source/indonesia-database-for-policy-and-economic-research)** (World Bank, n.d.). Economic, fiscal, social, demographic, and infrastructure indicators for provinces and districts. The data end in 2020, and the database no longer appears to be updated.

## References

Badan Pusat Statistik. (n.d.). *Kode relasi* [Code relations]. WebGIS BPS. Retrieved December 26, 2026, from https://sig.bps.go.id/kode-relasi

Brehm, M. E., Brehm, P. A., Cassidy, A., & Cassidy, T. (2026). Resource booms, revenue sharing, and growth. *Journal of Development Economics*, *182*, Article 103811. https://doi.org/10.1016/j.jdeveco.2026.103811

Cassidy, T. (2025). Revenue persistence and public service delivery. *The Economic Journal*, *135*(670), 2017–2053. https://doi.org/10.1093/ej/ueaf022

Cassidy, T., Merdikawati, N., & Velayudhan, T. (2026). *Decentralization and development: Evidence from Indonesia's Village Law* [Working paper].

Cassidy, T., & Velayudhan, T. (2026). Government fragmentation and economic growth. *Review of Economics and Statistics*, *108*(2), 372–389. https://doi.org/10.1162/rest_a_01493

Johan, N., & Hillberry, R. H. (2026). *Subnational GDP for Indonesia: A district-level panel, 1996–2025* (Version 1.0) [Data set]. Purdue University Research Repository. https://doi.org/10.4231/FWEQ-VE94

LPEM FEB UI. (n.d.). *Business Economic Sustainability Tracker (BEST)* [Data set]. Retrieved December 26, 2026, from http://best.lpem.org/?id=93

Martinez-Bravo, M., Mukherjee, P., & Stegmann, A. (2017). The non-democratic roots of elite capture: Evidence from Soeharto mayors in Indonesia. *Econometrica*, *85*(6), 1991–2010. https://doi.org/10.3982/ECTA14125

Pasaribu, D. H. (2020). *Natural resource prices and welfare: Evidence from Indonesia's coal and palm oil boom* (Working Papers in Trade and Development No. 2020/16). Arndt-Corden Department of Economics, Australian National University. https://ideas.repec.org/p/pas/papers/2020-16.html

Sjahrir, B. S., Kis-Katos, K., & Schulze, G. G. (2014). Administrative overspending in Indonesian districts: The role of local politics. *World Development*, *59*, 166–183. https://doi.org/10.1016/j.worlddev.2014.01.008

World Bank. (n.d.). *Indonesia Database for Policy and Economic Research (INDO-DAPOER)* [Data set]. Retrieved December 26, 2026, from https://databank.worldbank.org/source/indonesia-database-for-policy-and-economic-research

## License

This guide is licensed under [CC BY 4.0](../LICENSE).
