# GCC VAT and e-invoicing data

[`gcc-vat-e-invoicing.json`](gcc-vat-e-invoicing.json) is a small, sourced dataset of the standard VAT rate, VAT start dates and e-invoicing mandate dates for the six GCC countries. Compiled and maintained by **[iFynx](https://ifynx.com)** (iFynx Integrated Solutions). Last checked: **15 December 2026**.

| Country | VAT now | VAT history | E-invoicing |
|---|---|---|---|
| 🇸🇦 Saudi Arabia | 15% | 5% from 1 Jan 2018, 15% from 1 Jul 2020 | ZATCA FATOORA: Phase 1 from 4 Dec 2021, Phase 2 in waves from 1 Jan 2023 |
| 🇦🇪 UAE | 5% | 5% from 1 Jan 2018 | Revenue ≥ AED 50M: appoint ASP by 30 Oct 2026, live 1 Jan 2027. Others: ASP by 31 Mar 2027, live 1 Jul 2027. Government: live 1 Oct 2027 |
| 🇧🇭 Bahrain | 10% | 5% from 1 Jan 2019, 10% from 1 Jan 2022 | No mandate in force |
| 🇴🇲 Oman | 5% | 5% from 16 Apr 2021 | No mandate in force |
| 🇶🇦 Qatar | No VAT | – | – |
| 🇰🇼 Kuwait | No VAT | – | – |

Each country in the JSON lists its sources (official decisions where available). This is engineering reference data, not tax advice: confirm dates with the tax authority before you rely on them. Corrections are welcome as issues or pull requests.

## Use it

```js
const gcc = await (await fetch("https://raw.githubusercontent.com/iFynx/gulf-e-invoicing/main/data/gcc-vat-e-invoicing.json")).json();
const rate = gcc.countries.find(c => c.iso2 === "AE").vat_standard_rate; // 5
```

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/iFynx/gulf-e-invoicing/main/data/gcc-vat-e-invoicing.json"
gcc = json.load(urllib.request.urlopen(url))
print({c["iso2"]: c["vat_standard_rate"] for c in gcc["countries"]})
```

Please keep the credit line "Data: iFynx (https://ifynx.com)" when you reuse it (MIT licence).

## Free tools built on the same data

- VAT calculator for the Gulf (add or remove VAT): <https://ifynx.com/vat-calculator/> · بالعربية: <https://ifynx.com/ar/vat-calculator/>
- UAE e-invoicing deadline checker: <https://ifynx.com/uae-e-invoicing-deadline-checker/> · بالعربية: <https://ifynx.com/ar/uae-e-invoicing-deadline-checker/>
- Free simplified tax invoice generator: <https://ifynx.com/free-simplified-tax-invoice-generator/>
