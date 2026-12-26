**Why this stopped**  TYC 5360-1167-1 really faded. Three of four infrared measurements cleared our follow-up threshold, and the star had a bright dust disc and deep dips years before 2019. A planetary collision remains **inconclusive**.<br>
**What could reopen it**  Spectra during and outside a dip could expose accretion. Simultaneous optical and resolved infrared monitoring could test whether fresh dust appears before a new fade.

# A dusty star that keeps fading · Inconclusive evidence for a collision

A collision between growing planets could throw hot dust into orbit. The dust would shine in infrared light and might later block our view of the star. We checked 5,243 stars for long fades and followed the eligible ones in infrared light. The search recovered [HD 166191](https://arxiv.org/abs/2203.02366), a published impact candidate. **We found no convincing new collision.**

One result is worth keeping. A star in Lepus, about 2,160 light-years away, lost a typical **12% of its visible light** on the nights we could check in spring and summer 2019. A second telescope saw it too. Its infrared light rose in the same year. We fitted the star and its neighbour separately in a decade of infrared images. The extra light falls close to the fading star. The crucial missing observation is an infrared measurement during the 131 days spanned by the main Gaia dips.

- **Established** — Repeated, almost colourless fading. Gaia and ASAS-SN agree. Earlier ASAS observations show similar episodes in 2001 and 2005.
- **Probable** — Infrared brightening associated with this star. The September 3.4 µm change reaches only 2.35 times the empirical scatter. The four-measurement test failed.
- **Inconclusive** — A new impact. Changes in an existing disc can both obscure the star and alter how much starlight the dust absorbs. The data cannot establish their order.

![ASAS-SN and Gaia dimming, a decade of infrared changes, the retrospective rank, and two September difference images with the star and neighbour marked](figure.png)

*In A, dashed lines mark WISE observations. The three off-scale losses are 0.64, 0.93 and 3.23 mag. The first two markers overlap. In B, we separate the markers by 26 days for legibility. Both bands were measured together. In C, a higher score requires both colours to brighten twice. In D, red marks extra light near the circle. The cross marks the neighbouring star. East is right.*

## What was already known

This star is **TYC 5360-1167-1**, also TIC 317603510, Gaia DR4 2995576720721521280, 2MASS J05543998−1447038 and Peyton-2. Several public analyses from December 2026 report this star. We independently selected it in the survey and then used those reports during follow-up. The ASAS-SN data below come from Kim’s deposit. **We claim no discovery priority.**

| Earlier record | Earlier measurement | Check here |
|---|---|---|
| [Olafson, bright sample](https://github.com/carson-olaf/gaia-dr4-deep-dimming/blob/230c4144d00df0ee52d2c981429637c91cdcf6ea/verify/arm2_bright_vetted.csv) and [Kochenin, all-sky sample](https://github.com/YourKey/gaia-dr4-anomalies/blob/d7acba0f4832604863311d03ddd11f58fc8761e1/data/allsky_meta.csv) | Included among 344 and 1,807 stars respectively | Fourth by the original W2 statistic, second of 951 under the retrospective rule |
| [Kochenin, infrared steps](https://github.com/YourKey/gaia-dr4-anomalies/blob/d7acba0f4832604863311d03ddd11f58fc8761e1/data/ir_steps_meta.csv) | 2019.15 step, +5.95% and +7.90% in the blended light | Separate fits to both stars, two seasons below |
| [Kim, JJS-DIP-DY-K, 25 December version](https://doi.org/10.5281/zenodo.25629309) | 12 faint Gaia transits, renewed fading in 2026 and an infrared rise | 12 transits in six groups, plus 24 independent ground-based nights in the shorter fixed window |
| [Peyton, § on Peyton-2, revision dated 26 December](https://www.alphaxiv.org/abs/2612.peyton-survey-unseen-lens-dusty-star-oddities) | Dips back to 2001. Deblended unTimely flux up about 11% in February 2019 in each band | From individual WISE frames, +8.9% and +10.3% relative to February 2018. Reference levels differ. Both methods share the WISE photons. |

## What decided the follow-up

### Visible light

We froze the interval at the centres of the first and last qualifying Gaia bins, 1 April to 11 August 2019. ASAS-SN measured a median **0.134 mag** fade on 24 nights, compared with 189 nights outside the event in the same cameras. The empirical scatter was 0.018 mag. Including flagged detections gives 0.124 mag on 32 nights. An 82-day gap leaves the duration of any individual dip uncertain.

Gaia measured 12 faint transits between 1 April and 6 October. The median change in blue minus red was −0.001 mag in the 11 with both colours. The nearby star changed by just +0.001 mag in Gaia G. Separate Gaia measurements on 3 March were near normal after the February infrared visit. ASAS-SN also recorded earlier short lows. Picking the first Gaia dip as the onset would create a misleading sequence.

### Infrared light

A star 6.42 arcseconds northwest lies about one WISE resolution element away. The catalogue treated the pair as one source in 322 of 326 single-exposure rows. We fitted both positions in each half-year visit using ten local stars to measure the response to a point source. We then subtracted the previous year’s image, allowing the response to change. We let the extra light choose its own position.

| 2019 visit vs same season in 2018 | Target change | Neighbour change | Offset of extra light from target | Change / empirical scatter |
|---|---:|---:|---:|---:|
| 25 Feb · 3.4 µm | +8.9% | +2.9% | 0.52″ | 3.75 |
| 25 Feb · 4.6 µm | +10.3% | −6.2% | 0.81″ | 3.67 |
| 23 Sep · 3.4 µm | +5.6% | +2.0% | 0.61″ | **2.35** |
| 23 Sep · 4.6 µm | +9.1% | −1.4% | 0.16″ | 3.25 |

Each change had to exceed three times the larger of the field-star and off-event target scatter, with a positive residual within 2″ and no comparable neighbour explanation. All four positions passed. A change confined to the neighbour leaves 2.5–5.2 times more squared residual in the images. The weakest change failed the amplitude test. Pixels and overlapping annual differences are correlated. These ratios are descriptive and cannot be multiplied into a detection probability.

### Physical interpretation

| Quantity | Evidence and limitation |
|---|---|
| Distance and brightness | DR4 parallax 1.509 ± 0.014 mas gives 663 ± 6 pc by direct inversion, about 2,160 light-years. G = 11.45, BP−RP = 0.39. |
| Star | DR4 gives 7,832 K and log g = 4.18. DR3 FLAME estimates 1.71 solar masses, 1.73 solar radii and 10.2 solar luminosities under a single-star model. Conflicting spectroscopic parameters make the age unreliable. |
| Obscuring area | A 0.134-mag loss blocks 11.6% of the light, equivalent to an opaque patch of radius 0.34 stellar radii for a uniformly bright star. A diffuse cloud could be larger. |
| Pre-existing dust | AllWISE W3 = 6.59, W4 = 3.86 mag. Relative to a 6,200–8,000 K blackbody normalized at 2MASS J, this is roughly 37–48 times the stellar flux at 12 µm and 390–510 times at 22 µm. The old disc is unmistakable. |
| Extra emission | The February rise is about 2.2 mJy in each band. A single added blackbody gives roughly 1,280 K then 900 K in September. The allowed colours overlap widely. There is no measured cooling trend. |
| Radial velocity | Of 38 Gaia velocities, five during the extended faint interval have median 36.5 km/s and 33 outside have median 35.5 km/s. The respective scatters are 2.6 and 3.1 km/s. Sparse sampling leaves companions and accretion open. |

## How the survey worked

The all-sky Gaia DR4 variability screen returned 124,775 dippers. A main-sequence colour and luminosity cut, G < 16, and precise parallaxes above 1 mas left 12,834. Further variability and colour cuts left 5,243 epoch curves. We required multiple faint bins spanning at least 30 days. Of **1,556 sustained-dip stars**, 960 had at least three baseline and two event-window NEOWISE visits. Of the other 596, 551 lacked the baseline, 42 had no usable visits and three lacked the remaining coverage. A catalogue magnitude cannot substitute for dated visits.

For each run we measured the second-brightest 4.6 µm visit from two years before the start to a year after the end against the median before that window. We kept the strongest run per star. HD 166191 led at +0.408 mag. Its own pre-existing dust shows why a completely dust-free selection misses plausible impacts. The known examples informed the cuts. Injections through the optical selection recovered 90% of 0.20-mag, 400-day fades, 52% at 150 days and 16% of 0.60-mag, 90-day dips. This does not measure completeness for impacts.

The **retrospective** comparison paired two visits around the dip with the same seasons a year earlier. We ranked stars by their weakest brightening over both bands and visits. HD 166191 scored 0.286 mag, this star 0.069 and the next 0.028. This star ranks third of 1,352 if we relax the historical baseline requirement. The extra higher score comes from a very bright, saturation-prone source. The rank is a prioritization tool chosen after seeing the data. It supplies no false-alarm probability or collision rate.

See the [decision ledger](leads.csv), [test freeze and full checks](JOURNAL.md) and [offline replay](REPRODUCE.md).

## External Handoff

A suitable group is the University of Arizona debris-disc team that studied HD 166191.<br>
Identify TYC 5360-1167-1 at 05h54m39.98s, −14°47′03.9″ and resolve its northwest neighbour.<br>
Obtain high-resolution Hα, lithium and metal-line spectra in and out of a dip to test youth, accretion and binarity.<br>
Pair optical monitoring with resolved infrared spectra to distinguish a new dust pulse from repeated obscuration.<br>
Credit the earlier reports above. No external contact or submission has been made.
