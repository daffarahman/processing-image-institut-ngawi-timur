# Highlight-preserving enhancement for backlit and spotlight photos

In a backlit photo, the subject can be hard to see against a bright window. In a spotlight photo, a lamp can already be well exposed while the fabric around it is almost black. In both cases, we wanted to reveal shadow detail while preserving the color and texture that the camera had captured in the bright areas. The two examples can be run offline in [ours.ipynb](ours.ipynb).

## What each paper does well

**Wang et al. (2022) — tones and color in underexposed photos.** Wang estimates illumination from Lab lightness, applies an adaptive logarithmic tone curve, and compensates RGB saturation after brightening. The strongest evidence is agreement with a correctly exposed reference. On IEC, Wang ranked first among the methods in the paper’s Table 3 for structural similarity, lightness ordering, and pixel accuracy. Strong backlighting exposed a weakness. In Fig. 22, brightening white clouds faded the surrounding sky color. The paper gives no separate spotlight evaluation. [Wang et al., Table 3](https://covis-unt.github.io/papers/2022Wang.pdf#page=10) · [Fig. 22](https://covis-unt.github.io/papers/2022Wang.pdf#page=11)

**Lecca (2023) — shadow visibility under backlight and spotlight.** REK makes a brighter copy by multiplying the RGB channels by the same gain. Dark pixels receive more of that copy, while bright pixels retain more of the original. Lecca tested this directly on 70 real backlight and spotlight photos. The user chooses the exponent $p$. On those images, $p=1$ sometimes lost highlight detail, $p=7$ left shadows dark, and $p=3$ or $5$ gave a better balance. Deep shadow noise could become more visible, and existing color casts persisted. The study evaluated visibility and naturalness without paired reference exposures. [Lecca, §§3–5](https://doi.org/10.1007/s42979-023-02145-w)

For a dark subject in front of a window or next to a spotlight, REK had the more directly relevant tests. For a photograph that was underexposed across most of the frame, Wang had stronger evidence for recovering its tones and saturation. The papers used different test sets, which motivated a comparison on the same inputs.

## Why Ours uses the brightest channel

An early version placed a strict limit on how much each pixel could brighten. It protected windows and lamps, but also held back the correction on generally underexposed photos. We wanted a dark foreground to receive most of its requested correction, even when a small part of the frame was bright.

`ours(rgb)` estimates a target lightness from the scene and calculates the corresponding RGB lift. It scales that lift by $(1-v^2)^3$, where $v$ is the largest of the pixel’s original red, green, and blue values on a 0–1 scale. Using the largest channel matters for colored lights. A bright red lamp can have moderate average brightness even when its red channel is close to clipping. At $v=0.2$, the pixel receives about 88% of the requested lift. At $v=0.9$, it receives less than 1%. A shared RGB correction direction preserves hue as lightness and saturation change. [Implementation](ours.ipynb)

## What the comparison showed

These are measurements from this repository using REK at $p=3$. Each photo was processed at a maximum side of 512 pixels and given equal weight in its dataset average.

| Dataset | Measurement | REK | Wang | Ours |
| --- | --- | ---: | ---: | ---: |
| BSIMAGE · 70 photos | Highlight lightness change ↓ | 0.8743 | 3.1875 | **0.0069** |
| | Shadow lightness gain | 25.12 | 20.36 | 19.36 |
| IEC · 116 pairs | Lightness error ↓ | 16.69 | **9.02** | 9.32 |
| | Chroma error ↓ | 3.32 | 2.63 | **2.49** |
| | Saturation error ↓ | 0.0897 | **0.0567** | 0.0583 |
| LoL · 15 pairs | Lightness error ↓ | 32.18 | 10.73 | **10.68** |
| | Chroma error ↓ | 9.57 | **7.65** | 7.78 |
| | Saturation error ↓ | 0.1689 | **0.1384** | 0.1385 |

On BSIMAGE, Ours kept bright pixels closest to the input while delivering about **95% of Wang’s shadow lift**. REK brightened shadows the most. These measurements use Lab lightness ($L^*$). Highlight change is the mean absolute change where any input channel reaches 0.90. Shadow gain is the mean signed change where mean RGB is below 0.20 and every channel is below 0.40. Lifting noise can also increase that number. The BSIMAGE averages pool backlight and spotlight scenes. Judging color accuracy on those scenes would require paired normal exposures. [BSIMAGE dataset](https://tev.fbk.eu/resources/imageenhancement)

On IEC and LoL, the errors measure agreement with the reference photo in Lab lightness, Lab chroma, and HSV saturation. Ours came closer to the reference than REK on all three measures in both datasets. Wang retained the lowest saturation error on both. The clearest gain for Ours was highlight preservation, with tone and saturation errors close to Wang’s on the paired photos.

## Run it

Open [ours.ipynb](ours.ipynb) and run all cells to compare **Input**, **REK**, **Wang**, and **Ours**. Set `PHOTO` in the first code cell to process your own image. Set `OUTPUT_PNG` to a new filename to save the result at the original resolution. The optional benchmark cell documents the local dataset layout. The Wang replication and its equation-by-equation walkthrough are in [wang.ipynb](wang.ipynb).
