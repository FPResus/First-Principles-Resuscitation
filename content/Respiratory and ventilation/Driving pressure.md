---
title: Driving pressure
aliases:
  - ΔP
status: Needs review
section: Mechanical ventilation
tags:
  - ventilation
  - ards
  - lung-protective
  - example
learned-from: Example entry. Edit it or delete it once you've added your own.
created: 2026-11-10
reviewed:
---

> [!summary] Key points
> - **Driving pressure (ΔP) = plateau pressure − total PEEP.** In a passive patient it also equals tidal volume divided by respiratory system compliance.
> - It describes how hard each breath stretches the lung that is actually open, rather than the lung predicted from height.
> - In ARDS, a higher ΔP is associated with higher mortality. A common target is **below 15 cmH₂O**.
> - Plateau pressure needs an **inspiratory hold** in a patient who isn't breathing against the ventilator.

## Definition

$$
\Delta P = P_{\text{plat}} - \text{PEEP}_{\text{total}} = \frac{V_T}{C_{RS}}
$$

P<sub>plat</sub> is the plateau pressure during an end-inspiratory hold. PEEP<sub>total</sub> is the set PEEP plus any auto-PEEP, measured with an end-expiratory hold. V<sub>T</sub> is the tidal volume and C<sub>RS</sub> the static compliance of the respiratory system.

## Why it matters

Tidal volume is set per kilogram of **predicted body weight**, which estimates the size of a normal lung. In ARDS much of the lung is collapsed or flooded, so the lung that can actually take a breath is far smaller than PBW suggests. Compliance falls roughly in proportion to that loss, so dividing V<sub>T</sub> by compliance scales the breath to the lung that is really being ventilated. A high ΔP means the breath is large for the available lung, whatever the mL/kg figure says.

A 2015 analysis of 3,562 ARDS patients from nine randomized trials found that ΔP was the ventilator variable most strongly associated with survival. Lower tidal volumes and higher PEEP were associated with benefit only when they brought ΔP down.[^1]

> [!caution] Association, not proof
> These findings come from observational re-analyses, not from a trial that set ventilation by ΔP. Use it alongside low tidal volumes and a plateau limit of 30 cmH₂O, not instead of them.

## Measuring it on the ventilator

1. Make sure the patient is passive: sedated, not triggering or fighting the breath.
2. Press the inspiratory hold and read P<sub>plat</sub> once the pressure settles, usually after 0.5 to 1 second.
3. Press the expiratory hold to measure total PEEP, including auto-PEEP.
4. Subtract: ΔP = P<sub>plat</sub> − PEEP<sub>total</sub>.

The usual targets come from the ARDS Network trial and later observational data.[^2][^3]

| Setting or measurement | Usual target |
|---|---|
| V<sub>T</sub> | 6 mL/kg PBW (range 4–8) |
| P<sub>plat</sub> | 30 cmH₂O or less |
| ΔP | Below 15 cmH₂O |

## Worked example

V<sub>T</sub> 420 mL, P<sub>plat</sub> 28 cmH₂O and PEEP 12 cmH₂O, with no auto-PEEP.

ΔP = 28 − 12 = **16 cmH₂O**, so C<sub>RS</sub> = 420 ÷ 16 ≈ 26 mL/cmH₂O. Dropping V<sub>T</sub> to 360 mL with the same compliance brings ΔP down to about 14 cmH₂O.

Related entries: [[Plateau pressure]] and the [[Oxygen-hemoglobin dissociation curve|oxygen–hemoglobin dissociation curve]].

## Practice questions

> [!question] Question 1
> A ventilated ARDS patient has V<sub>T</sub> 450 mL, P<sub>plat</sub> 31 cmH₂O and total PEEP 14 cmH₂O. Calculate ΔP and C<sub>RS</sub>, and say what you would change.

> [!success]- Answer
> ΔP = 31 − 14 = 17 cmH₂O, and C<sub>RS</sub> = 450 ÷ 17 ≈ 26 mL/cmH₂O. Both P<sub>plat</sub> (over 30) and ΔP (over 15) are above target. Reduce V<sub>T</sub>, checking it against 6 mL/kg PBW, accept a higher PaCO₂, and recheck both pressures.
>
> **Discussion.** Raising PEEP lowers ΔP only if it recruits lung and compliance improves. If it overdistends instead, P<sub>plat</sub> rises as much as PEEP does and ΔP stays the same or gets worse.

> [!question] Question 2
> Why can a tidal volume of 6 mL/kg PBW still injure the lungs in severe ARDS?

> [!success]- Answer
> PBW estimates the size of a normal lung. In severe ARDS the aerated lung may be a small fraction of that, so 6 mL/kg PBW can still overstretch the part that is open. ΔP shows this because it scales V<sub>T</sub> to the measured compliance.

## References

[^1]: Amato MBP, Meade MO, Slutsky AS, et al. Driving pressure and survival in the acute respiratory distress syndrome. *N Engl J Med*. 2015;372(8):747-755.
[^2]: Acute Respiratory Distress Syndrome Network. Ventilation with lower tidal volumes as compared with traditional tidal volumes for acute lung injury and the acute respiratory distress syndrome. *N Engl J Med*. 2000;342(18):1301-1308.
[^3]: Bellani G, Laffey JG, Pham T, et al. Epidemiology, patterns of care, and mortality for patients with acute respiratory distress syndrome in intensive care units in 50 countries. *JAMA*. 2016;315(8):788-800.
