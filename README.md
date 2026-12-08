# Dhaka Metro Rail Open Data (MRT Line 6)

Free, machine-readable data for the **Dhaka Metro Rail** (MRT Line 6, Uttara North to Motijheel): all stations in English and Bangla, the official fare chart, the train timetable, and the planned lines 1, 5 North and 5 South.

Maintained by **[MetroPoth](https://metropoth.com)**, the free Dhaka Metro app for route search, fares, next-train times and card balance.

ঢাকা মেট্রোরেলের স্টেশন, ভাড়া ও সময়সূচির ফ্রি ডেটা। অ্যাপে দেখতে চাইলে: **[মেট্রোপথ](https://metropoth.com/bn/blog)**

## Files

| File | What's inside |
|---|---|
| [`data/stations.json`](data/stations.json) / [`.csv`](data/stations.csv) | 17 Line 6 stations in order, English + Bangla names, open or under construction |
| [`data/fares.json`](data/fares.json) / [`.csv`](data/fares.csv) | Official single-journey fare between every pair of stations (Taka) |
| [`data/timetable.json`](data/timetable.json) | Train frequency by time of day: Sunday–Thursday, Saturday, Friday |
| [`data/lines.json`](data/lines.json) | All MRT lines (6, 1, 5N, 5S) with their stations and status |

## Fare rules

- Tk 5 per km, **minimum Tk 20, maximum Tk 100**
- **10% off** with an MRT Pass or Rapid Pass
- **25% off** for senior citizens (65+) and passengers with disabilities (ticket office only)

Example: Uttara North to Motijheel is **Tk 100** (Tk 90 with a pass). Look up any trip in seconds on the [Dhaka Metro fare calculator](https://metropoth.com).

## Use it

```js
const res = await fetch('https://raw.githubusercontent.com/iamgazimasud/dhaka-metro-open-data/main/data/fares.json');
const { stations, matrix } = await res.json();
const fare = matrix[stations.indexOf('un')][stations.indexOf('far')]; // Uttara North → Farmgate = 70
```

## Sources

- Fares: DTCA fare notice of 8 Sep 2022, published by DMTCL (dmtcl.gov.bd)
- Timetable: DMTCL timetable, updated 1 Sep 2026. Holidays and notices can change it.

This is a community dataset. Spotted something out of date? Open an issue.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, including commercially. Please credit **"MetroPoth (metropoth.com)"** with a link.
