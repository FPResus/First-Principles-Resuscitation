---
title: Oxygen–hemoglobin dissociation curve
aliases:
  - OHDC
  - Oxyhemoglobin dissociation curve
status: Studying
section: Oxygen transport
tags:
  - oxygen
  - hemoglobin
  - gas-exchange
  - example
learned-from: Example entry. Edit it or delete it once you've added your own.
created: 2026-11-10
reviewed:
---

> [!summary] Key points
> - The curve is **sigmoid** because O₂ binding is cooperative: each O₂ that binds makes hemoglobin take up the next one more readily.
> - **P50**, the PaO₂ at which hemoglobin is 50% saturated, is about **27 mmHg** in normal adult blood (pH 7.40, 37 °C).
> - **Right shift** (higher P50, easier unloading): acidosis, hypercapnia, fever, more 2,3-BPG.
> - **Left shift** (lower P50, tighter binding): alkalosis, hypothermia, less 2,3-BPG, carboxyhemoglobin, methemoglobin, fetal hemoglobin.
> - The flat upper part protects saturation while PaO₂ falls from 100 to about 60 mmHg. Below that, saturation and O₂ content fall steeply.

## Why the curve is sigmoid

Hemoglobin is a tetramer of two α and two β chains, and each chain carries a heme group that binds one O₂ molecule. Deoxygenated hemoglobin sits in a low-affinity **tense (T) state**. As O₂ binds, the molecule shifts toward the high-affinity **relaxed (R) state**, so the later binding sites fill more easily than the first. That cooperative binding produces the S shape. The Hill coefficient for normal adult blood is about 2.7. Myoglobin, which has a single binding site, has a coefficient of 1 and a hyperbolic curve.[^1]

## Landmarks worth memorizing

These points come from the standard adult curve at pH 7.40 and 37 °C.[^3]

| PaO₂ (mmHg) | SaO₂ (%) | Where you see it |
|---:|---:|---|
| 100 | 97–98 | Arterial blood on room air |
| 60 | about 90 | The shoulder of the curve, a common treatment threshold |
| 40 | about 75 | Mixed venous blood at rest |
| 27 | 50 | P50 |

> [!pearl] Why 90% matters
> Above about 60 mmHg the curve is flat, so a large fall in PaO₂ barely changes the saturation. Below it, every further drop in PaO₂ costs a lot of saturation and O₂ content. A patient sitting at 90% has very little reserve left.

## Shifts of the curve

A right shift raises P50: hemoglobin gives up O₂ more readily at any given PaO₂, which helps unloading in working tissue. A left shift lowers P50: hemoglobin holds on to O₂ more tightly, which helps loading in the lungs but makes delivery to tissue harder.

| Right shift (higher P50) | Left shift (lower P50) |
|---|---|
| Acidosis (more H⁺) | Alkalosis (less H⁺) |
| Hypercapnia | Hypocapnia |
| Fever | Hypothermia |
| More 2,3-BPG: chronic hypoxemia, anemia, altitude | Less 2,3-BPG: stored blood |
| | Carboxyhemoglobin and methemoglobin |
| | Fetal hemoglobin |

The effect of CO₂ and H⁺ on O₂ affinity is the **Bohr effect**. Its mirror image, the **Haldane effect**, is that deoxygenated blood carries more CO₂.

## Carbon monoxide

CO binds hemoglobin with roughly 200 to 250 times the affinity of O₂, and it does two separate kinds of damage. It occupies binding sites, which lowers O₂ content, and it shifts the rest of the curve to the left, so the O₂ that is still bound is released less readily in tissue. Standard two-wavelength pulse oximeters count carboxyhemoglobin as oxyhemoglobin, so SpO₂ can look normal in serious poisoning. See [[Carbon monoxide poisoning]].

## Saturation is not content

Arterial O₂ content, in mL of O₂ per dL of blood, is

$$
\text{CaO}_2 = (1.34 \times \text{Hb} \times \text{SaO}_2) + (0.003 \times \text{PaO}_2)
$$

with Hb in g/dL, SaO₂ as a fraction and PaO₂ in mmHg. At normal pressures almost all of the content is bound to hemoglobin and dissolved O₂ adds very little, so an anemic patient can have a normal SaO₂ and a low CaO₂.[^2]

## Practice questions

> [!question] Question 1
> A patient pulled from a house fire has an SpO₂ of 99% on a standard pulse oximeter. Why is that reading misleading, and how does carbon monoxide reduce O₂ delivery?

> [!success]- Answer
> Two-wavelength oximeters can't tell carboxyhemoglobin from oxyhemoglobin, so they over-read. CO lowers O₂ content by occupying heme sites, and it shifts the remaining curve to the left so tissue unloading is impaired. Measuring COHb needs CO-oximetry.
>
> **Discussion.** PaO₂ is usually normal too, because dissolved O₂ is unaffected. Neither the SpO₂ nor the PaO₂ reflects the fall in content.

> [!question] Question 2
> List four factors that shift the curve to the right, and explain why a right shift helps exercising muscle.

> [!success]- Answer
> Acidosis, hypercapnia, a rise in temperature and more 2,3-BPG. Working muscle is warmer and more acidic and produces more CO₂, so hemoglobin releases more O₂ at the PO₂ found in its capillaries.

## References

[^1]: West JB, Luks AM. *West's Respiratory Physiology: The Essentials*. 10th ed. Wolters Kluwer; 2016.
[^2]: Collins JA, Rudenski A, Gibson J, Howard L, O'Driscoll R. Relating oxygen partial pressure, saturation and content: the haemoglobin–oxygen dissociation curve. *Breathe*. 2015;11(3):194-201.
[^3]: Severinghaus JW. Simple, accurate equations for human blood O₂ dissociation computations. *J Appl Physiol*. 1979;46(3):599-602.
