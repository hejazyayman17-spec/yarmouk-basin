| **Item**        | **Detail**                                                                       |
|-----------------|----------------------------------------------------------------------------------|
| Project         | Updating the Hydropolitical Baseline Study of the Yarmouk Tributary Basin        |
| To              | Water Diplomacy Center / Project Management                                      |
| Through         | Dr. Feras Ghammaz, Research Group III Lead                                       |
| Prepared by     | Dr. Ayman Hijazi, Irrigation Expert (Syrian team), GCSAR                         |
| Responds to     | Memorandum of 2 December 2026 (assessment: partially satisfactory)               |
| Date and status | 11 December 2026; draft for RG III Lead review before submission                 |
| Enclosures      | Inception Report with Part 4 revisions in Track Changes; response tracking sheet |

# Summary

RG III thanks the reviewers and accepts all four observations. Revised
wording for each is inserted in Part 4 as tracked changes, so that every
change can be accepted or rejected individually. Items that depend on
data access, other research groups or WDC are marked as pending; they
are not presented as agreed.

| **Ref.** | **Subject**                      | **Position** | **Revised sections**                        | **Still needed**                    |
|----------|----------------------------------|--------------|---------------------------------------------|-------------------------------------|
| RGIII-1  | Agricultural water accounting    | Accepted     | 4.6.2, 4.6.3, 4.9.4.2, 4.13, 4.15           | Local efficiencies and records      |
| RGIII-2  | Validation and abstraction       | Accepted     | 4.9.4.2, 4.9.8.1                            | Data permissions; agreed thresholds |
| RGIII-3  | GRACE interpretation             | Accepted     | 4.3, 4.6, 4.9.4.3, 4.9.8.1, 4.11, 4.13–4.15 | RG II confirmation of handover      |
| RGIII-4  | Sectors and component boundaries | Accepted     | 4.9.4.2, 4.9.8.2                            | Agreement of RG I, II, IV leads     |

# Point-by-point response

## RGIII-1 Complete agricultural water-accounting framework

**Observation.** The approach emphasizes crop evapotranspiration and
proxy estimates, while the ToR requires distinctions among crop
requirements, net and gross irrigation demand, water applied, conveyance
losses, actual withdrawals, consumptive use and return flows.

**Action requested.** A transparent calculation and accounting framework
defining each variable, its source or method, resolution and
reconciliation with the basin water balance; measured and estimated
values distinguished.

**Response.** Accepted. Part 4 now keeps the eight quantities separate
(Annex A), labels every value as measured, administrative,
satellite-derived, modelled or estimated, and gives a worked example
(Annex B). Reconciliation rule: withdrawal enters the basin balance
once, at the source; return flow re-enters once, at the receiving water
body; ETc is never reported as abstraction.

**Changes made in Part 4:**

- Equations (1) to (8) and a variables table added to 4.9.4.2.

- ETo method changed: FAO-56 Penman–Monteith becomes the primary method
  where inputs are measured or validly bias-adjusted; Hargreaves–Samani
  becomes the checked fallback. The submitted text had the reverse
  order. Wind, which Hargreaves–Samani does not use, was the largest
  single source of NASA POWER bias in the Mafraq cell.

- Objectives (4.6.2), research questions (4.6.3), work plan (4.13) and
  outputs (4.15) aligned.

**Pending.** Local application and conveyance efficiencies, abstraction
records, and agreement on the basin water-balance definitions.

## RGIII-2 Ground validation and abstraction estimates

**Observation.** Satellite indicators alone cannot establish actual
withdrawal volumes or irrigation-system losses with sufficient
reliability; validation and data gaps need more detail.

**Action requested.** Define the use of crop and irrigation statistics,
local crop coefficients, irrigation technologies and efficiencies,
return-flow assumptions, official abstraction data and independent
checks of satellite products.

**Response.** Accepted. A validation plan and a priority irrigation data
register are added (Annex C). Satellite estimates will not be reported
as measured withdrawals. The NDVI–Kc relations, derived under other
climatic conditions, are treated as candidates that must pass a local
test.

**Changes made in Part 4:**

- Validation plan and data register added to 4.9.8.1.

- NDVI–Kc and olive relations marked provisional in 4.9.4.2.

**Pending.** Access permissions, named data focal points, feasibility of
field verification, and agreement on the proposed acceptance thresholds.

## RGIII-3 GRACE groundwater interpretation

**Observation.** The report proposes identifying groundwater depletion
at local scales from GRACE/GLDAS, despite coarse resolution and
attribution limits.

**Action requested.** Restrict GRACE results to defensible scales,
present them as contextual evidence, and transfer aquifer-specific
assessment to the hydrogeological component.

**Response.** Accepted. GRACE/GLDAS is limited to regional
storage-anomaly context. RG III will not map or attribute local or
aquifer-specific depletion; RG II leads that assessment. If the basin
signal cannot be resolved, no basin-local value will be reported.

**Changes made in Part 4:**

- “Groundwater depletion tracking”, its research question, the
  instruction to identify the most depleted areas, and the related
  output and work-plan entries are replaced.

- The risk response “use GRACE proxy” for unmonitored pumping is
  replaced by pumping records and low, central and high estimates with
  RG II.

**Pending.** RG II confirmation of the handover (inputs, scale, period
and date).

## RGIII-4 Sector coverage and component boundaries

**Observation.** Methods for livestock, industrial and other significant
non-agricultural demand are less developed than the urban component;
runoff, drought and groundwater analyses overlap other packages.

**Action requested.** Expand the non-agricultural method where sectors
are material and agree a responsibility/output matrix.

**Response.** Accepted. A sector method table is added (Annex D) and a
responsibility and handover matrix is proposed (Annex E). Meteorological
drought indices remain with RG IV; RG III contributes the remote-sensing
agricultural stress timeline.

**Changes made in Part 4:**

- Sector table added to 4.9.4.2.

- Responsibility and handover matrix added to 4.9.8.2.

**Pending.** Confirmation by the RG I, RG II and RG IV leads, including
handover months.

# Further revisions identified by RG III

These were not raised in the memorandum and are included as tracked
changes for the RG III Lead to confirm.

## Correction to the Hargreaves–Samani coefficient

Section 4.9.4.2 printed KT = 0.00185 TD² − 0.0433 TD + 0.423. The
published constant (Samani, 2000) is 0.4023. For a daily temperature
range of 10 to 14 °C the printed value would raise ET0 by about 13 to
14%. The equation is corrected; any preliminary ET0 computed with the
printed constant should be recalculated.

## Climate input correction and its validated coverage

RG III will use bias-adjusted inputs only where validation supports
them. Cross-validation results from the Syrian irrigation platform
(validation statistics file) are:

| **NASA POWER cell (station)** | **What the leave-one-year-out test covers**                      | **ET0 bias, raw → corrected** | **RMSE, mm/day** |
|-------------------------------|------------------------------------------------------------------|-------------------------------|------------------|
| 32.5°N 36.25°E (Mafraq)       | All inputs including wind                                        | +21.5% → +1.4%                | 1.22 → 0.60      |
| 32.5°N 35.625°E (Irbid)       | Temperature and humidity only (same measured wind on both sides) | +11.5% → +0.3%                | 0.48 → 0.15      |
| 33.0°N 35.625°E (Quneitra)    | Temperature and humidity only (same NASA wind on both sides)     | +10.3% → +0.3%                | 0.38 → 0.12      |

Only the Mafraq cell is validated for the complete ET0 calculation. Wind
remains an open uncertainty in the other two cells. No reference station
is yet available for northern Hauran or As-Suwayda; results there will
be flagged as uncalibrated.

## Interpretation limits

- Land-use and demand changes during 2011–2024 will be examined for the
  effects of conflict and displacement separately from climate effects;
  a fall in irrigated area will not be read as improved water management
  without evidence.

- Lack of water-consumption data for the occupied Syrian Golan will be
  recorded as a limitation of the basin water balance; open-data
  estimates may be added if their reliability can be shown.

# Annex A. Water-accounting framework

\(1\) Crop evapotranspiration: ETc = Kc × ET0; under water stress,
ETc,adj = Ks × Kc × ET0.

\(2\) Net irrigation requirement: NIR = max(0, ETc − Peff − ΔS − CR).
Leaching is added only where salinity data justify it.

\(3\) Gross irrigation demand at source (theoretical): GIR = NIR / (Ea ×
Ec).

\(4\) Water applied at field (AW): measured, or estimated as NIR / Ea.
Source withdrawal (W): metered, or estimated as AW / Ec.

\(5\) Conveyance and distribution loss: L = W − AW.

\(6\) Consumptive use of withdrawn water: CU = irrigation-supplied ET +
non-beneficial evaporation.

\(7\) Return flow: RF = W − CU = recoverable RF + non-recoverable RF
(storage change over the season stated or assumed zero).

\(8\) Volume: V \[m³\] = 10 × depth \[mm\] × irrigated area \[ha\].

ET0 reference evapotranspiration; Kc crop coefficient; Ks stress
coefficient; Peff effective rainfall; ΔS soil-water contribution; CR
capillary rise; Ea application efficiency; Ec conveyance and
distribution efficiency.

| **Variable (unit)** | **Method**                                                           | **Main source**                           | **Scale / step**                 | **Status label**                      | **Main uncertainty**                 |
|---------------------|----------------------------------------------------------------------|-------------------------------------------|----------------------------------|---------------------------------------|--------------------------------------|
| ET0 (mm/day)        | FAO-56 Penman–Monteith; Hargreaves–Samani fallback                   | Stations; bias-adjusted NASA POWER        | Station or grid cell; daily      | Measured inputs / modelled            | Wind; station representativeness     |
| Kc, Ks (–)          | Stage-based Kc; NDVI–Kc only if verified; Ks from soil-water balance | FAO-56, local calendars, Sentinel-2/MODIS | Crop and stage; dekadal          | Estimated                             | Transferability; mixed pixels        |
| ETc (mm)            | Eq. (1)                                                              | Derived                                   | Field or pixel; daily to monthly | Modelled                              | ET0 and Kc                           |
| Peff, ΔS, CR (mm)   | Documented effective-rainfall method; soil-water balance             | Rain gauges, CHIRPS, soil data            | Cell; daily to monthly           | Estimated                             | Rainfall bias; soil depth            |
| NIR (mm; m³)        | Eq. (2) and (8)                                                      | Derived                                   | Irrigated unit; monthly          | Modelled                              | Area and crop map                    |
| Irrigated area (ha) | Classification checked against records                               | Imagery, agricultural statistics          | Field/sub-basin; season          | Satellite-derived / administrative    | Rainfed–irrigated confusion          |
| Ea, Ec (–)          | By irrigation system and conveyance type                             | Field records, surveys, literature range  | Irrigated unit; season           | Estimated unless measured             | Often the largest in W               |
| GIR, AW (m³)        | Eq. (3) and (4)                                                      | Derived or farm records                   | Irrigated unit; monthly          | Modelled or measured                  | Efficiencies; deficit irrigation     |
| W (m³)              | Meters or pumping records; else Eq. (4)                              | Water authorities, operators              | Source; monthly                  | Measured / administrative / estimated | Unlicensed wells                     |
| L, CU, RF (m³)      | Eq. (5) to (7)                                                       | Derived                                   | Sub-basin; season                | Modelled                              | Evaporation share; recoverable share |

# Annex B. Illustrative worked example

| **Quantity (10 ha, one month)**                                 | **Surface irrigation** | **Drip irrigation** |
|-----------------------------------------------------------------|------------------------|---------------------|
| Assumed ET0; Kc; Peff = ΔS = CR = 0                             | 200 mm; 1.0            | 200 mm; 1.0         |
| ETc = NIR                                                       | 200 mm = 20,000 m³     | 200 mm = 20,000 m³  |
| Assumed Ea; Ec                                                  | 0.60; 0.80             | 0.85; 0.90          |
| Water applied AW = NIR / Ea                                     | 33,333 m³              | 23,529 m³           |
| Withdrawal W = AW / Ec                                          | 41,667 m³              | 26,144 m³           |
| Conveyance loss L = W − AW                                      | 8,333 m³               | 2,614 m³            |
| Consumptive use CU (non-beneficial evaporation assumed 5% of W) | 22,083 m³              | 21,307 m³           |
| Return flow RF = W − CU                                         | 19,583 m³              | 4,837 m³            |
| Recoverable RF (assumed 70% of RF)                              | 13,708 m³              | 3,386 m³            |

All inputs are hypothetical and only show the calculation; they are not
basin estimates. Full supply without stress or leaching is assumed.

# Annex C. Validation plan and data register

- Irrigated area and crop type: independent ground-truth points held out
  from training, high-resolution imagery and agricultural statistics;
  report a confusion matrix, user and producer accuracy. Proposed
  target: overall accuracy of at least 85%.

- ET0: station comparison by leave-one-year-out testing; report bias,
  RMSE and number of days per cell.

- Kc and ETc: compare NDVI-derived Kc (including the olive relation)
  with stage-based FAO-56 Kc and local crop calendars, and ETc with
  WaPOR actual ET for well-watered fields. WaPOR is a modelled product,
  not a field measurement. Proposed rule: keep an NDVI–Kc relation only
  if its seasonal bias is within ±10%; otherwise use stage-based Kc.

- Abstraction and efficiency: compare estimates with meters, pumping
  records or operator data where access is granted. Without such data,
  report low, central and high estimates; never label them as measured.

- Calibration data are never reused as validation data. Verification
  uses records, surveys and visual checks; any flow-measurement campaign
  would be a change of scope requiring approval.

| **Data item**                         | **Likely holder**                                        | **Priority** | **Fallback**                                |
|---------------------------------------|----------------------------------------------------------|--------------|---------------------------------------------|
| Daily station weather                 | National meteorological and agricultural research bodies | Critical     | Bias-adjusted NASA POWER                    |
| Crop area and crop calendar           | Ministries of Agriculture                                | Critical     | Satellite classification; regional calendar |
| Irrigation system by area             | Ministries of Agriculture; farmer associations           | Critical     | Survey sample; stated shares                |
| Application and conveyance efficiency | Irrigation directorates; JVA                             | High         | Literature range, marked provisional        |
| Well inventory, pumping, meters       | Water resources authorities (shared with RG II)          | Critical     | Low / central / high estimate               |
| Soil depth and water-holding capacity | Ministries of Agriculture                                | High         | Global soil products                        |
| Livestock and industrial records      | Agriculture and industry statistics                      | Medium       | District statistics                         |

# Annex D. Non-agricultural demand

| **Sector**                                            | **Method**                                                      | **Data needed**                         | **Fallback**                                   |
|-------------------------------------------------------|-----------------------------------------------------------------|-----------------------------------------|------------------------------------------------|
| Domestic (including displaced and refugee population) | Population × per-capita supply; network losses shown separately | Utility records, population data        | WorldPop/GHSL with a low–high per-capita range |
| Livestock                                             | Head count by type × unit water use                             | Agricultural census, veterinary records | District statistics with a stated range        |
| Industry                                              | Licensed or metered use; else activity × water intensity        | Licences, utility records               | Screening estimate with a range                |
| Other (tourism, institutions)                         | Screened for materiality                                        | Utility records                         | Reported qualitatively if immaterial           |

Proposed materiality rule, to be agreed: a sector is estimated
separately if it may exceed 1% of total basin demand.

# Annex E. Proposed responsibility and handover matrix

| **Shared variable or analysis**                                           | **Lead**         | **Supports**               | **Proposed handover** |
|---------------------------------------------------------------------------|------------------|----------------------------|-----------------------|
| Study boundary, grid, water year, units                                   | Integration lead | All RGs                    | End of Month 1        |
| Station and gridded climate data, bias-adjusted ET0 inputs, projections   | RG IV            | RG III (irrigation expert) | Month 2               |
| LULC, irrigated area, CN maps                                             | RG III           | RG I, RG II                | Month 4               |
| Surface runoff and regulated flows, dams, diversions                      | RG I             | RG III, RG IV              | Month 5               |
| ETc, NIR, GIR, sectoral demand, consumptive use, return flows             | RG III           | RG I, RG II                | Month 5               |
| Groundwater abstraction, recharge, aquifer storage change and attribution | RG II            | RG III                     | Month 6               |

Months are project months. The matrix takes effect only when agreed by
the component leads.

# References

- Allen, R.G., Pereira, L.S., Raes, D., Smith, M. (1998). Crop
  evapotranspiration. FAO Irrigation and Drainage Paper 56.

- Kamble, B., Kilic, A., Hubbard, K. (2013). Estimating crop
  coefficients using remote sensing-based vegetation index. Remote
  Sensing, 5(4), 1588–1602.

- Samani, Z. (2000). Estimating solar radiation and evapotranspiration
  using minimum climatological data. Journal of Irrigation and Drainage
  Engineering, 126(4).

- Syrian irrigation platform, data/correction/validation_stats.json:
  github.com/virgo7799ah-code/syria-irrigation-platform
