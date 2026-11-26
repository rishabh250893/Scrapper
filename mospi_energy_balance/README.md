# India electricity consumption by sector (MoSPI Energy Balance, KToE)

One-time extract, pulled 26 Nov 2026.

## Source
- Publisher: Ministry of Statistics and Programme Implementation (MoSPI), Energy Statistics, Energy Balance
- API: `https://api.mospi.gov.in/api/energy/getEnergyRecords`
- Filters: `indicator_code=1` (Energy Balance in KToE), `use_of_energy_balance_code=2` (Consumption), `energy_commodities_code=8` (Electricity), years 2012-13 to 2023-24
- Portal: https://www.mospi.gov.in/

## File
`electricity_consumption_by_sector_ktoe.csv`, one row per financial year. Unit: kilotonnes of oil equivalent (KToE).

| Column | MoSPI end-use sector / sub-sector |
|---|---|
| industry_total | Industry (all reported under "Non-specified"; MoSPI gives no sub-industry split for electricity) |
| agriculture_forestry | Others > Agriculture/Forestry |
| commercial_public_services | Others > Comm. and Public Services |
| residential | Others > Residential |
| others_non_specified | Others > Non-specified-Others |
| others_total | Others (sum of the four above) |
| transport_rail | Transport > Rail |
| transport_total | Transport (rail is the only non-zero sub-sector) |
| non_energy_use | Non-energy use (zero in all years) |
| final_consumption | Final consumption |

Sub-sectors with zero in every year (iron and steel, chemicals, road, aviation and others) are dropped.

## Checks
- Sub-sectors sum to `others_total` and sectors sum to `final_consumption` in every year, within ±0.01 KToE (rounding).
- 2023-24 values are published as whole numbers; earlier years carry two decimals.

## Caveats
- This is the energy-balance view (KToE), not the CEA/NDAP "sector-wise electricity consumption" series in GWh. To convert: 1 KToE = 11.63 GWh.
- 2023-24 may be provisional. UNVERIFIED: check status against the latest MoSPI Energy Statistics India publication.
