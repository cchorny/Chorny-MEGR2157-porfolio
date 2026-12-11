
# A06 – Parametric Design and Engineering Drawings

## Introduction

The objective of this assignment was to continue working with the bracket designed in A05 and create a multiview engineering drawing. The dimensions of the bracket were based on the previous strength and stiffness calculations.

For this assignment, I focused primarily on developing the engineering drawing, displaying the important dimensions, and including general manufacturing tolerances.

## Previous Bracket Design

The bracket was previously designed using Aluminum 6061-T6. Each of the five features was analyzed individually to determine the minimum dimensions required for strength and stiffness.

Strength was the governing design requirement for all five features under the simplified loading conditions used in A05.

The following table compares the calculated minimum dimensions for strength with the dimensions used in the current SolidWorks model.

| Feature | Strength Minimum (in) | CAD Dimension (in) |
|---|---:|---:|
| A - Cylinder diameter | 0.771 | 0.800 |
| B - Connecting bar thickness | 0.150 | 0.250 |
| C - Bottom beam height | 0.671 | 0.750 |
| D - Side wall thickness | 0.060 | 0.250 |
| E - Upper cantilever height | 0.424 | 0.600 |

## Engineering Drawing

### Initial Drawing Layout

I started by opening the completed bracket from A05 and creating a new engineering drawing in SolidWorks.

I selected an ANSI B drawing sheet and used the front view as the starting point because it clearly displayed the opening where the bracket would attach to the T-beam.

I then used the projected view tool to create the top view, right-side view and isometric view.

![Initial engineering drawing](A6_1.webp)

*Figure 1: Initial multiview drawing with the main bracket dimensions and original isometric orientation.*

The drawing was arranged using third-angle projection, with the top view located directly above the front view and the right-side view located to the right of the front view.

I began dimensioning the main bracket using the Smart Dimension tool. This included the overall width and height, internal opening dimensions, bottom thickness and upper cantilever thickness.

### Adjusting the Drawing Layout

After placing the initial views, I noticed that the drawing was concentrated on the left side of the sheet. There was also an issue with the original isometric view because most of the cylindrical strap support was hidden behind the bracket.

To improve the drawing, I returned to the SolidWorks part and created a custom viewing orientation that displayed the cylindrical support facing outward.

I then replaced the original isometric view with the custom angled view and adjusted the spacing between the drawing views.

![Updated engineering drawing](A6_2.webp)

*Figure 2: Updated drawing layout with additional dimensions and a custom angled view showing the cylindrical strap support.*

While repositioning the front view, SolidWorks left behind several blue lines from the previous location of the drawing geometry. These lines remained visible even after moving the view.

I was able to correct this issue by performing a forced rebuild using Ctrl + Q. This removed the leftover graphics without removing the drawing views or their dimensions.

### Drawing Dimensions

The following dimensions were obtained directly from the SolidWorks model.

| Description | Dimension (in) |
|---|---:|
| Overall bracket width | 3.00 |
| Main bracket height | 2.75 |
| Bracket depth | 1.00 |
| Top opening width | 0.48 |
| Internal opening width | 2.50 |
| Internal opening height | 1.40 |
| Bottom beam thickness | 0.75 |
| Upper cantilever thickness | 0.60 |
| Connecting bar width | 0.80 |
| Connecting bar height | 0.50 |
| Connecting bar depth | 0.25 |
| Cylinder diameter | 0.80 |
| Cylinder length | 0.75 |

## Tolerances

### General Manufacturing Tolerances

A general tolerance block was added to the engineering drawing based on the assignment requirements.

| Decimal Places | Tolerance (in) |
|---|---:|
| X.X | ± 0.02 |
| X.XX | ± 0.01 |
| X.XXX | ± 0.005 |

The tolerance block allows dimensions to have different levels of manufacturing precision depending on the number of decimal places specified on the drawing.

Tighter tolerances are generally more important for mating surfaces and features that directly affect the function of the part. Less critical exterior dimensions can typically have larger tolerances, which can reduce manufacturing difficulty and cost.

### T-Beam Sliding Fit

The specified T-beam dimensions were compared with the dimensions of the current bracket model.

| Feature | T-Beam Nominal Dimension (in) | Bracket Opening (in) |
|---|---:|---:|
| Stem width | 0.498 | 0.480 |
| Overall flange width | 2.4964 | 2.500 |
| Flange height | 1.499 | 1.400 |

The comparison revealed that the top opening and internal height of the bracket would need to be increased before the bracket could properly slide onto the specified T-beam.

Although the overall flange width has nominal clearance, the engineered tolerances would still need to be verified to ensure that interference does not occur during assembly.

The current drawing documents the existing model dimensions. Further modifications would be necessary to achieve the three specified sliding fits.

## Final Engineering Drawing

After completing the dimensions and adjusting the drawing views, I filled in the title block with the drawing title, material, drawing number and my name.

I also included the general tolerance block and identified the drawing as using third-angle projection.

![Final engineering drawing](A6_3.webp)

*Figure 3: Final engineering drawing of the T-beam support bracket, including the front, top, right-side and custom angled views, dimensions, general tolerances and title block.*

The final drawing provides a representation of the current bracket geometry and communicates the main dimensions of the individual features.

## SolidWorks Files

The SolidWorks part and engineering drawing can be downloaded using the following links.

- [Download SolidWorks bracket part](bracket_design_2.SLDPRT)
- [Download SolidWorks engineering drawing](bracket_design_A6.SLDDRW)

## What I Learned

One of the main things I learned from this assignment was how important the placement and orientation of drawing views are. The original isometric view did not clearly display the cylindrical support, even though it was an important part of the bracket. Creating a custom view made it easier to understand the geometry without adding unnecessary drawing views.

I also learned that creating a solid model and creating an engineering drawing require different considerations. A part can appear complete in SolidWorks, but once the dimensions are displayed on a drawing, it becomes easier to identify potential problems with assembly and manufacturing.

For example, comparing the opening dimensions with the specified T-beam dimensions revealed that some of the clearances would need to be adjusted. This showed me why it is important to check mating dimensions and tolerances instead of relying only on the appearance of the model.

Another important consideration is the relationship between manufacturing tolerances and cost. A mating surface may require a tighter tolerance because it directly affects assembly, while a non-critical exterior surface may not require the same level of precision. Applying unnecessarily tight tolerances to every dimension could increase machining and inspection costs.

The previous strength calculations also demonstrated how analytical equations could be used to control dimensions in a parametric model. For example, the bending stress equation determined the minimum diameter of the cylindrical strap support. Connecting that equation directly to the diameter in SolidWorks would allow the dimension to update when the applied load or material properties changed. For the current model, the calculated dimensions were entered manually rather than being controlled directly by analytical equations.

Overall, this assignment helped me understand how engineering drawings communicate design information and how dimensions, tolerances and drawing views contribute to the manufacturing and assembly of a mechanical part.

## Conclusion

A multiview engineering drawing was created from the bracket designed in A05. The drawing includes third-angle projection, the main feature dimensions, general manufacturing tolerances and a completed title block.

The drawing documents the current bracket design. Additional work would be required to complete the parametric equations and verify the engineered sliding fits.
