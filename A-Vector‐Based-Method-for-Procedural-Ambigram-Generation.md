### A Vector-Based Method for Procedural Ambigram Generation

**Author:** Scott VanRavenswaay

[Full PDF version](https://paperclipmaximizer.ai/fambigen.pdf)
---
### Abstract: 

Rotational ambigrams - typographic designs that read as the same or a different word when rotated 180 degrees - represent a significant artistic and geometric challenge. Manual creation of ambigrams is a specialized skill requiring extensive trial and error. Until now, automated approaches have either relied on specialized fonts created by an artist with such skill, or are only semi-automated relying on an actual human-in-the-middle approach. This paper presents a novel, fully procedural method for generating ambigrammatic glyphs from pairs of characters using a purely vector-based approach. Our method avoids the complexities and artifacts of raster-space techniques by leveraging a sequence of affine transformations and Boolean path operations. We first align two source glyphs, derived from any TrueType font, by their geometric centroids. A smaller, scaled version of the resulting merged path is then generated. Finally, we apply a Boolean XOR operation between the original merged path and its scaled-down counterpart to create a clean, single-stroke "outline" glyph. This technique is computationally efficient, resolution-independent, and provides a tunable parameter for controlling the final stroke weight, offering a robust foundation for automated ambigram generation tools for designers and artists.

**Keywords:** Procedural Generation, Ambigrams, Vector Graphics, Computational Typography, Boolean Operations, PathOps, Fonts.

---

#### 1. Introduction

The creation of ambigrams is a design discipline that combines artistic creativity with geometric constraints. A rotationally symmetric ambigram must form a legible character when viewed both upright and upside-down. This dual-state requirement makes their manual design a non-trivial task. While previous work has explored specific solutions[1] involving manual usage of a vector graphics editor[1], a generalized, procedural approach remains a compelling challenge.

This paper details a method for automatically generating an ambigrammatic glyph that fuses two source characters (e.g., 'a' and 'b'). Our primary contribution is a purely vector-based pipeline that constructs a hollow "outline" style ambigram from existing general-purpose fonts readily available on the user's computer or downloadable from the Internet. This method avoids the common pitfalls of rasterization-based approaches, such as aliasing artifacts and computational expense, by operating directly on the glyphs' mathematical path data.


#### 2. Methodology

Our approach transforms two source glyph paths, `P₁` and `P₂`, into a single, rotationally symmetric ambigram path, `P_ambigram`. The process consists of three main stages: alignment, merging, and outlining. The vector processing pipeline of our fambigram application is shown below.

```mermaid
graph LR
    subgraph Input ["Input Parameters"]
        direction TB
        A["Character Pair (c1, c2)"]
        B["TrueType Font"]
        C["Scale Factor (e.g., 0.88)"]
    end
    
    subgraph Stage1 ["Glyph Preparation & Alignment"]
        direction TB
        D["Extract vector paths P1, P2 from font"]
        E["Rotate P2 by 180° → P2'"]
        F["Calculate centroids C1, C2"]
        G["Translate paths to origin:<br/>P1_aligned = translate(P1, -C1)<br/>P2_aligned = translate(P2', -C2)"]
        H["Boolean Union:<br/>P_base = union(P1_aligned, P2_aligned)"]
        
        D --> E --> F --> G --> H
    end
    
    subgraph Stage2 ["Outline Generation"]
        direction TB
        I["Calculate P_base center and bounds"]
        J["Create scaling transform:<br/>T(center) × S(scale_factor) × T(-center)"]
        K["Apply transform:<br/>P_scaled = apply_transform(P_base, transform)"]
        L["Boolean XOR:<br/>P_ambigram = P_base ⊕ P_scaled"]
        
        I --> J --> K --> L
    end
    
    subgraph Output ["Output"]
        direction TB
        M["Save P_ambigram as SVG"]
        N["Optional: Render to PNG"]
    end
    
    A --> D
    B --> D
    C --> J
    H --> I
    L --> M
    M --> N
```

**2.1. Initial Glyph Preparation**

Given a character pair (`c₁`, `c₂`), we first extract their corresponding vector paths from a given TrueType font. The path for the second character, `P₂`, is immediately rotated by 180 degrees (π radians) to create `P₂'`.

**2.2. Centroid Alignment and Merging**

To create a coherent composite shape, the two paths must be aligned. We employ a centroid alignment technique. The geometric centroid `C = (c_x, c_y)` of each path's bounding box is calculated. Each path is then translated by `-C` to align its center with the origin `(0,0)`.

These two individually centered paths are then merged into a single base shape, `P_base`, using a boolean `union` operation.

```python
# Pseudocode for alignment and merge
path1_aligned = translate(path1, -centroid1)
path2_aligned = translate(path2_rotated, -centroid2)

P_base = union(path1_aligned, path2_aligned)
```

**2.3. Outline Generation via XOR Operation**

The final stylistic effect is achieved by creating an outline of `P_base`. This is accomplished by subtracting a smaller, scaled version of the path from itself.

First, a scaled-down path, `P_scaled`, is created by applying an affine transformation that scales `P_base` toward its own geometric center. The `scale_factor` (e.g., 0.88) is a key tunable parameter that directly controls the thickness of the final outline.

```python
# Pseudocode for scaling transform
bounds = P_base.bounds
center = get_center(bounds)
scale_factor = 0.88

# Transform moves path to origin, scales it, then moves it back
transform = T(center) * S(scale_factor) * T(-center) 
P_scaled = apply_transform(P_base, transform)
```

Finally, a boolean **exclusive-or (XOR)** operation is performed between the base path and the scaled path. The XOR operation (`P_base` ^ `P_scaled`) yields the regions present in one path or the other, but not both. This elegantly produces both the outer boundary and the correct inner boundaries for any holes in the glyph, resulting in a clean outline `P_ambigram`.

```
// Final operation
P_ambigram = P_base XOR P_scaled
```

This method proved more robust than a simple `difference` operation, which failed to correctly render the outlines of interior holes in some cases.

#### 3. Results

The described `outline` strategy successfully generates single-stroke ambigrammatic glyphs for a wide variety of character pairs. The resulting paths are clean, fully vector, and can be saved as SVG files or composed into a final raster image. As the process avoids rasterization until the final rendering stage, it is fast and resolution-independent. Figure 1 shows some example outputs for the pair 'ab'.

!['ab' glyphs generated by fambigen using TTFs](https://github.com/scottvr/fambigen/blob/adf8f92d82d61bc1d7811d8a17d6ad66748cd8c0/assets/ab-swatch.png)

>Using the hexadecimal number `deadbeef` as an example string with 18 different fonts from the author's `Windows\Fonts` directory:

![deadbeef sampels](https://github.com/scottvr/fambigen/blob/d9b0dcef629826dac4677d7b217a571ca84e6706/assets/deadbeef-samples.png)

#### 4. Discussion and Future Work

The primary strength of this method is its simplicity and robustness in that it can work with any TrueType Font, needs no GPU nor expensive machine learning training[2], and does not need any prior knowledge of the font it is to work with. By relying on a small set of vector operations, it avoids the complex failure modes encountered during our experiments with raster-space skeletonization and dilation, which included low-level library crashes and unrecoverable visual artifacts.

The main limitation is that the aesthetic quality is highly dependent on the geometric relationship between the two source characters. Not all pairs produce a legible result, necessitating a "human-in-the-loop" to judge the output, but considering the use cases are all for human consumption (visual arts, tattoos, etc), this is really just a matter of taste.

This work opens several avenues for future research:
* **Automated Legibility Scoring:** Implementing a **Hausdorff distance** or similar calculation to compare the generated glyph against the canonical source characters could provide a quantitative "legibility score." This would allow the system to automatically select the best-performing strategy or parameters for any given pair.
* **Advanced Alignment Strategies:** Moving beyond simple centroid alignment to an iterative **shape registration** approach could yield more natural and clever alignments by searching for an optimal fit that maximizes overlap or minimizes a distance metric.
* **Exploring Other Styles:** The "half-letters" strategy we designed, where the top halves of characters are clipped and merged, represents a promising direction for creating stylistically different ambigrams and warrants further development.

#### 5. Conclusion

We have presented a robust and efficient method for the procedural generation of outline-style rotational ambigrams. By operating exclusively in vector space with boolean path operations, our technique provides a reliable foundation for tools aimed at assisting artists and designers in the complex task of ambigram creation. The potential for integrating automated quality scoring and more advanced alignment algorithms suggests future improvements for this type of computational typography.


#### 6. Code and Examples

- The source code is for fambigen is available at https://github.com/scottvr/fambigen
- A Typeface gallery demonstrating a non-cherry-picked pass over all 406 TrueType Fonts in the `c:\windows\Fonts` directory on the author's personal computer can be seen at https://killsignal.net/deadbeef


#### 7. References
[1] Loviscach, Joern. Finding Approximate Ambigrams and Making them Exact. In *The Eurographics Association*. https://doi.org/10.2312/egsh.20101039

[2] Boheng Zhao1 Rana Hanocka2 Raymond A. Yeh1. 1Dept. of CS, Purdue University 2Dept. of CS, University of Chicago. AmbiGen: Generating Ambigrams from Pre-trained Diffusion Model. 