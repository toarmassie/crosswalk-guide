# Handling Crosswalks in Panel Data

A short guide to handling administrative units that change over time in panel data, using an Indonesian district split (*pemekaran*) as the example. It comes with the 2024 BPS area codes in CSV format.

I wrote this guide because I had a hard time finding resources on how to handle a crosswalk. Finding the crosswalk itself was straightforward, but I did not understand what to do with it or what the options were. The content comes from discussions with several people, and I hope it is a useful starting point for others facing the same problem.

**Read the guide:** [Online](guide/README.md) | [PDF](guide/crosswalk_guide.pdf) | [LaTeX source](guide/crosswalk_guide.tex)

## The four options

Suppose district A1 is split into A1, A2, and A3 between 2010 and 2020. The guide works through four ways to handle this:

| Option | Main advantage | Main disadvantage |
|---|---|---|
| 1. Leave the data as they are | Practical | A1 changes artificially, and the panel is unbalanced |
| 2. Keep only districts present in every year | Practical, balanced panel | Loses units, and A1 still changes artificially |
| 3. Trace districts back to their original boundaries | Compares the same area over time | More cleaning, fewer units |
| 4. Leave the data as they are and add a post-split dummy | Little extra cleaning | Assumes every split has the same effect |

## Area code data

The files in [`data/`](data/) contain 2024 area codes compiled from the [BPS Kode Relasi site](https://sig.bps.go.id/kode-relasi).

| File | Level | Rows |
|---|---|---|
| [`provinsi_2024.csv`](data/provinsi_2024.csv) | Province | 38 |
| [`kabupaten_kota_2024.csv`](data/kabupaten_kota_2024.csv) | District (regency/city) | 514 |
| [`kecamatan_2024.csv`](data/kecamatan_2024.csv) | Subdistrict | 7,277 |
| [`desa_kelurahan_2024.csv`](data/desa_kelurahan_2024.csv) | Village | 84,085 |
| [`bps_area_codes_2024.csv`](data/bps_area_codes_2024.csv) | All levels combined | 84,098 |

### Columns

| Column | Description |
|---|---|
| `kodeprov`, `namaprov` | Province code (2 digits) and name |
| `kodekab`, `namakab` | District code (4 digits) and name |
| `kodekec`, `namakec` | Subdistrict code (7 digits) and name |
| `kodekel`, `namakel` | Village code (10 digits) and name |
| `kodeprov_kemendagri` | Ministry of Home Affairs (Kemendagri) province code, in `provinsi_2024.csv` only |
| `source` | Source of the row, in the village and combined files |

BPS codes are nested: the first 2, 4, and 7 digits of a village code give its province, district, and subdistrict.

### Before you use the data

- **BPS and Kemendagri codes differ.** For example, code 92 is Papua Barat Daya in BPS but Papua Barat in Kemendagri. These files have Kemendagri codes for provinces only. For lower levels, use the [BPS site](https://sig.bps.go.id/kode-relasi).
- **Some subdistrict names are missing.** Subdistricts 7202013, 7203011, 8103011, and 9408053 (37 villages) have no name in the combined file and are not in `kecamatan_2024.csv`.
- **Some subdistricts have no villages listed.** 13 subdistricts in Kab. Asmat (9504) have blank village fields in the combined file.
- **Some rows were corrected.** 84 villages have `district corrected` in the `source` column.
- **This is a single year.** The files show the 2024 codes and do not link areas across years. For that, see the crosswalks below.

## Other resources for Indonesia

**Crosswalks**

- [Traviss Cassidy's code page](https://traviss-cassidy.com/code.html): village crosswalks across PODES waves from 1993 to 2025, with Stata do-files. The Dropbox folder under "Merging Earlier PODES Waves" also has district-level crosswalks, including a concordance with the area codes used in the World Bank's INDO-DAPOER database (listed below). Please cite the papers listed on that page.

**District-level GRDP on constant boundaries**

- [Subnational GDP for Indonesia, 1996–2025](https://purr.purdue.edu/publications/5221/1), on 2000 boundaries.
  Johan, N., & Hillberry, R. H. (2026). *Subnational GDP for Indonesia: A district-level panel, 1996–2025* (Version 1.0) [Data set]. Purdue University Research Repository. https://doi.org/10.4231/FWEQ-VE94
- [Indonesian District GDP, 1993–2013](https://traviss-cassidy.com/data.html), on 1993 boundaries.
  Brehm, M. E., Brehm, P. A., Cassidy, A., & Cassidy, T. (2026). Resource booms, revenue sharing, and growth. *Journal of Development Economics*, *182*, Article 103811. https://doi.org/10.1016/j.jdeveco.2026.103811

**Other district-level data**

- [BEST (Business Economic Sustainability Tracker)](http://best.lpem.org/?id=93), LPEM FEB UI: indicators for Indonesian regions, including data processed with a crosswalk to account for changes in province and district boundaries.
- [INDO-DAPOER (Indonesia Database for Policy and Economic Research)](https://databank.worldbank.org/source/indonesia-database-for-policy-and-economic-research), World Bank: economic, fiscal, social, demographic, and infrastructure indicators for provinces and districts. The data end in 2020, and the database no longer appears to be updated.

## Author

Ariel Toar Willem Massie

Last updated: 26 December 2026

## License

The guide and this README are licensed under [CC BY 4.0](LICENSE). You may share and adapt them as long as you give credit.

The area codes in `data/` come from BPS (Statistics Indonesia) and are not covered by this license. Please credit BPS as the source if you use them.
