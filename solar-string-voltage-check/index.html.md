# String Check: PV Calculator

> PV String Calculator: Voc Vmp MPPT check and NEC 690.7 string sizing

- Android app, Gerrit Schimpf
- Web: https://apps.schimpf.es/solar-string-voltage-check/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.solarstringvoltagecheck&hl=en
- Privacy policy: https://apps.schimpf.es/solar-string-voltage-check/privacy/
- Tools
- Contact: apps@schimpf.es
- DE: https://apps.schimpf.es/solar-string-voltage-check/de/index.md
- ES: https://apps.schimpf.es/solar-string-voltage-check/es/index.md

## About

String Check is a PV string calculator for installers and designers. Pick a module and an inverter, set the modules per string for each MPPT input, enter your design temperatures, and see at once whether the string fits.

The app runs the string voltage check on your phone: cold Voc against the inverter's maximum input voltage, cold Vmp and hot Vmp against the MPPT window. Every check shows pass or fail with the margin in volts and percent. It is a calculation aid. Compare the values with the datasheets and your local electrical code.

## Features

### Cold voc and hot vmp checks

- Cold Voc against the inverter's maximum input voltage
- Cold Vmp against the top of the MPPT window, hot Vmp against the bottom
- Temperature-corrected Voc and Vmp from the datasheet coefficients (default design range -10 to 40 °C, cell rise 30 °C)
- A margin bar per check shows how close the string is to its limit

### Modules per string

- Shows the minimum and maximum modules per string for your module and inverter
- One tap on Apply sets every MPPT input to a valid length
- If no length fits, the result names the limit that blocks it
- Up to 60 modules per string and 20 strings in parallel for each MPPT input

### Nec 690.7 string sizing

- NEC 690.7 mode corrects cold Voc with the datasheet coefficient, or with the 690.7(A) table down to -40 °C when the module has no Voc coefficient
- IEC mode uses the coefficient plus an optional safety margin on cold Voc
- Set the default standard once in Settings, or change it per check

### Module and inverter presets

- Built-in modules and inverters from JA Solar, Trina Solar, LONGi, Canadian Solar, Qcells, Jinko, Fronius, SMA, Huawei and Growatt
- Add your own with Voc, Vmp, Isc, Imp, temperature coefficients, MPPT range and start voltage
- Built-in values are typical datasheet values. Check them against the datasheet of the exact model you install

### Pdf report

- Share or save a PDF with the equipment, temperatures, every value, limit and margin
- Reports carry a watermark. Pro, bought in Google Play, removes it and adds your company name and logo to every report

### On site

- Saved checks with search, so you can reopen a solar string check later
- Home screen widget with the latest check and its verdict
- Temperatures in °C or °F, phone and tablet layouts, light and dark mode
- No account and no analytics. The app has no internet permission

## Screenshots

- [Result with margins](https://apps.schimpf.es/solar-string-voltage-check/screen-1.png)
- [Voltage range per MPPT](https://apps.schimpf.es/solar-string-voltage-check/screen-2.png)
- [Editor with suggestion](https://apps.schimpf.es/solar-string-voltage-check/screen-3.png)
- [Saved checks](https://apps.schimpf.es/solar-string-voltage-check/screen-4.png)
- [Presets](https://apps.schimpf.es/solar-string-voltage-check/screen-5.png)
- [Settings and standard](https://apps.schimpf.es/solar-string-voltage-check/screen-6.png)

## Calculators

- [What is the cold Voc of my string?](https://apps.schimpf.es/solar-string-voltage-check/cold-voc-temperature-correction-calculator/index.md): Cold Voc Calculator: Temperature Corrected Voc
- [How many modules can I put in one string?](https://apps.schimpf.es/solar-string-voltage-check/max-modules-per-string-calculator/index.md): Max Modules per String Calculator (Voc Vmp MPPT)
- [NEC table or datasheet coefficient for cold Voc?](https://apps.schimpf.es/solar-string-voltage-check/nec-table-or-coefficient-calculator/index.md): NEC 690.7 Table or Voc Coefficient: String Sizing

## Guides

- [NEC 690.7 String Sizing: Cold Voc Table](https://apps.schimpf.es/solar-string-voltage-check/nec-690-7-string-sizing/index.md): NEC 690.7 temperature correction factors for Voc, with the 690.7(A) table, the coefficient method and a worked string sizing example.
- [PV String Calculator: Voc Vmp MPPT Check](https://apps.schimpf.es/solar-string-voltage-check/pv-string-calculator/index.md): Calculate cold Voc, hot Vmp and max modules per string for your inverter, with the formulas and a worked example. Try the string voltage check here.

## Questions and answers

### What does the app check?

It checks a PV string against the inverter: cold Voc against the maximum input voltage, cold Vmp against the top of the MPPT window and hot Vmp against the bottom. Each check shows pass or fail with the margin in volts and percent.

### What does the app not do?

It does not size cables, calculate voltage drop or design a full system. It is a calculation aid, so compare the values with the datasheets and your local electrical code.

### Does it work offline, and where does my data stay?

Yes. The app has no internet permission, no account and no analytics. Checks, presets and your own entries stay on your device, and only a PDF you share leaves it.

### What is free and what needs a purchase?

Checks, presets and PDF export are free, but reports carry a watermark. Pro is a one-time purchase in Google Play that removes the watermark and adds your company name and logo to every report.

### Which Android versions does it support?

Android 8.0 (API 26) and newer, on phones and tablets.

### Can I use my own modules and inverters?

Yes. Pick from the built-in presets (JA Solar, Trina Solar, LONGi, Canadian Solar, Qcells, Jinko, Fronius, SMA, Huawei, Growatt) or add your own with Voc, Vmp, Isc, Imp, temperature coefficients and MPPT range. Built-in values are typical datasheet values, so check them against your exact model.
