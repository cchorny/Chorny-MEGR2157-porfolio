
# A05 – Design for Strength and Stiffness I

**Name:** Chris Chorny  
**Course:** MEGR 2156

## Introduction

The objective of this assignment was to design a bracket that attaches to a rigid T-beam and supports a loaded strap. The bracket needed to be designed with both strength and stiffness in mind while maintaining the necessary clearances for assembly.

I separated the bracket into five individual features, A through E, and analyzed each feature based on its loading conditions. After determining the minimum dimensions for each feature, I used those results to construct the bracket in SolidWorks.

## Design Requirements

The following values were used throughout the design and calculations.

| Description | Value |
|---|---:|
| Applied force per strap end | 600 lbf |
| Total applied force | 1200 lbf |
| Factor of safety | 4 |
| Maximum deflection per feature | 0.005 in |
| Strap width | 0.750 in |
| Strap breaking strength | 1475 lbf |
| T-beam dimension a | 0.498 in |
| T-beam dimension b | 0.9992 in |
| T-beam dimension c | 1.499 in |

I selected an applied force of 600 lbf, which falls within the specified loading range. Since the strap applies a force at both ends, the total force acting on the bracket is 1200 lbf.

### Design Assumptions

- The material is homogeneous and behaves elastically.
- The bracket and applied loading are symmetrical.
- The total force is divided equally between the two sides of the bracket.
- Direct shear failure and shear deflection are neglected.
- Each feature is analyzed using a simplified loading model.
- The maximum allowable deflection for each feature is 0.005 inches.
- Stress concentrations and combined loading at the connections are not included in the simplified hand calculations.

## Material Selection

I selected Aluminum 6061-T6 for the bracket because it provides a good combination of strength, weight and machinability. Steel would provide greater stiffness, but it would also increase the weight of the bracket. Aluminum was a reasonable choice for this design because the calculated dimensions could satisfy the simplified strength and stiffness requirements without making the bracket excessively large.

The following material properties were used in the hand calculations.

| Material Property | Value |
|---|---:|
| Material | Aluminum 6061-T6 |
| Yield strength | 40,000 psi |
| Modulus of elasticity | 10,000,000 psi |
| Allowable stress | 10,000 psi |
| Factor of safety | 4 |

![Aluminum 6061-T6 material properties](A5_4.png)

*Figure 1: Aluminum 6061-T6 material selection and mechanical properties from the SolidWorks material library.*

The material properties used in my hand calculations were rounded values that were close to the values listed in SolidWorks.

---

## Hand Calculations and Feature Analysis

### Feature A – Cylindrical Strap Support

Feature A is the cylindrical portion of the bracket that supports the strap. I treated this feature as a cantilever beam with a uniformly distributed load acting along its length.

The first step was to determine the reaction force and maximum bending moment at the fixed end. I then used the bending stress equation and the moment of inertia of a circular cross section to determine the minimum diameter required for strength.

The stiffness calculation was performed separately using the maximum allowable deflection.

![Feature A hand calculations](A5_Calc_A.png)

*Figure 2: Free body diagram, equilibrium equations, bending stress and stiffness calculations for Feature A.*

The minimum diameter required for strength was approximately 0.771 inches, while the minimum diameter required for stiffness was approximately 0.400 inches.

Since strength required the larger diameter, I selected a final diameter of 0.800 inches. The exposed length of the cylinder was set to 0.750 inches to accommodate the width of the strap.

### Feature B – Vertical Connecting Bar

Feature B connects the cylindrical strap support to the bottom of the main bracket. For the simplified calculations, I treated this feature as a rectangular bar subjected to axial tension.

The width of Feature B was selected to match the diameter of Feature A. I then calculated the minimum thickness required to resist the applied force and remain within the allowable deflection.

![Feature B hand calculations](A5_Calc_B.png)

*Figure 3: Free body diagram, axial stress and deflection calculations for Feature B.*

The minimum thickness required for strength was 0.150 inches, while the minimum thickness required for stiffness was 0.015 inches.

I selected a thickness of 0.250 inches to provide additional material at the connection and make the geometry easier to construct.

The combined length of Feature A and the thickness of Feature B also established the overall depth of the main bracket.

The axial loading assumption simplifies the calculations, but bending transferred from Feature A would also need to be considered in a more detailed analysis.

### Feature C – Bottom Horizontal Beam

Feature C is the bottom horizontal section of the main bracket. I modeled this feature as a simply supported beam with a concentrated load acting at its center.

Because the loading is symmetrical, each side of the beam supports half of the total applied force. The support reactions were used to determine the maximum bending moment before calculating the required cross-sectional dimensions.

![Feature C hand calculations](A5_Calc_C.png)

*Figure 4: Support reactions, maximum bending moment, bending stress and stiffness calculations for Feature C.*

The minimum height required for strength was 0.671 inches, while the minimum height required for stiffness was 0.454 inches.

I selected a height of 0.750 inches for the bottom beam. This provided additional material while keeping the overall dimensions relatively simple.

### Feature D – Vertical Side Walls

Feature D consists of the two vertical walls on either side of the bracket. Since the bracket is symmetrical, each wall was assumed to carry 600 lbf.

I treated each wall as an axially loaded rectangular bar and calculated the minimum wall thickness required for strength and stiffness.

![Feature D hand calculations](A5_Calc_D.png)

*Figure 5: Free body diagram, axial stress, deflection and minimum wall thickness calculations for Feature D.*

The minimum wall thickness required for strength was 0.060 inches, while the minimum thickness required for stiffness was 0.018 inches.

Although the calculated minimum thickness was relatively small, I selected a thickness of 0.250 inches to provide additional material and make the side walls more practical to manufacture.

### Feature E – Upper Cantilever Beams

Feature E consists of the two upper sections of the bracket that extend inward and make contact with the T-beam.

Each section was modeled as a cantilever beam subjected to a uniformly distributed load of 600 lbf. The maximum bending moment occurs at the connection between the cantilever and the vertical side wall.

![Feature E hand calculations](A5_Calc_E.png)

*Figure 6: Free body diagram, distributed loading, bending stress and stiffness calculations for Feature E.*

The minimum height required for strength was 0.424 inches, while the minimum height required for stiffness was 0.262 inches.

Based on these results, I selected a design height of 0.500 inches for each upper cantilever beam.

---

## Summary of Strength and Stiffness Calculations

The following table compares the minimum dimensions obtained from the strength and stiffness calculations with the dimensions selected for the design.

| Feature | Strength Minimum (in) | Stiffness Minimum (in) | Selected Dimension (in) |
|---|---:|---:|---:|
| A - Diameter | 0.771 | 0.401 | 0.800 |
| B - Thickness | 0.150 | 0.015 | 0.250 |
| C - Height | 0.671 | 0.454 | 0.750 |
| D - Thickness | 0.060 | 0.018 | 0.250 |
| E - Height | 0.424 | 0.262 | 0.500 |

Strength was the governing design requirement for all five features under the assumed loading conditions. The selected dimensions were rounded upward to provide additional material and simplify the construction of the bracket.

## Final Bracket Design Dimensions

| Description | Dimension (in) |
|---|---:|
| Overall bracket width | 3.000 |
| Upper bracket height | 2.750 |
| Bracket extrusion depth | 1.000 |
| Internal T-slot width | 2.500 |
| Internal T-slot height | 1.500 |
| Top opening width | 0.500 |
| Cylinder diameter | 0.800 |
| Exposed cylinder length | 0.750 |
| Feature B length | 0.500 |

These are the intended design dimensions established from the hand calculations and the geometry of the T-beam.

The dimensions were selected to provide nominal clearance between the bracket and the T-beam. Final manufacturing tolerances and fit classifications would require additional verification.

---

## SolidWorks Modeling Process

### Creating the Main Bracket

I started the SolidWorks model by creating the rectangular body of the bracket. The overall dimensions were determined using the dimensions of the T-beam along with the selected thicknesses of Features C, D and E.

The main body was then extruded to a depth of 1.000 inches.

After creating the rectangular body, I used an extruded cut to remove the internal material and create the opening for the T-beam.

![Main bracket sketch](A5_1.png)

*Figure 7: Dimensioned sketch used to establish the internal opening, bottom beam and vertical side walls of the bracket.*

During this stage, I had to make adjustments to the original dimensions of the sketch. The bottom section needed to be increased in thickness to match the results of the bending stress calculations, while the side walls could be reduced in thickness.

This was an important step because changing the dimensions of the main body also affected the location and dimensions of the features that were created afterward.

### Creating the Upper Cantilever Beams

After establishing the main opening, I created the two upper cantilever sections that allow the bracket to attach to the T-beam.

The two sections were positioned symmetrically so that the opening between them would remain centered.

![Upper cantilever sketch](A5_2.png)

*Figure 8: Dimensioned sketch used during the construction of the two upper cantilever sections.*

While modifying these features, I encountered a rebuild error because changes to the original bracket caused the sketch contours to intersect.

I corrected this by temporarily suppressing the affected feature, adjusting the sketch dimensions and then restoring the extrusion. This allowed me to continue using the existing model rather than having to start over.

The upper cantilever sketch went through several dimensional adjustments during the modeling process. The hand calculations established a minimum strength-based height of 0.424 inches and a selected design height of 0.500 inches.

### Completing the Main Bracket Body

Once the bottom beam, side walls and upper cantilever sections were constructed, I checked the overall appearance of the bracket before moving on to the strap support.

![Completed main bracket body](A5_3.png)

*Figure 9: Isometric view of the main bracket body containing Features C, D and E.*

At this point, the main bracket was constructed as a single solid body. The geometry provided an opening for the T-beam and a bottom surface where the remaining two features could be attached.

### Creating the Vertical Connecting Bar

The next step was to create Feature B underneath the main bracket.

I used a rectangular sketch with a width of 0.800 inches and a height of 0.500 inches. The rectangle was then extruded to a thickness of 0.250 inches.

One issue I encountered during this step was that the rectangular section was not centered underneath the bracket after the original dimensions were changed.

To correct this, I calculated the required distance between the edge of the bracket and the edge of the rectangular section.

Centering distance = (3.000 - 0.800) / 2

Centering distance = 1.100 inches

After correcting the positioning dimension, the connecting bar was centered underneath the main bracket.

### Creating the Cylindrical Strap Support

Feature A was the final geometric feature added to the bracket.

I created a circular sketch on the connecting bar with a diameter of 0.800 inches. The circle was then extruded 0.750 inches toward the open space underneath the bracket.

The cylinder was positioned near the lower edge of the connecting bar to provide clearance between the cylinder and the bottom of the main bracket.

The merge result option was used so that the cylinder and the rest of the bracket formed a single solid body.

### Completed SolidWorks Model

After completing all five features, I assigned Aluminum 6061-T6 to the model and rebuilt the part.

![Completed bracket isometric view](A5_5.png)

*Figure 10: Completed SolidWorks bracket with all five features and Aluminum 6061-T6 assigned.*

The completed model contains the main bracket, the two upper cantilever sections, the vertical connecting bar and the cylindrical strap support.

The dimensions of the model were developed using the results of the strength and stiffness calculations rather than selecting dimensions based only on appearance.

![Additional completed bracket view](A5_6.png)

*Figure 11: Additional view of the completed bracket showing the location of the cylindrical strap support and its connection to the main body.*

This view provides a better understanding of how the strap support extends underneath the bracket and how the individual features are connected.

## SolidWorks Part File

The completed SolidWorks part file can be accessed using the link below.

[Download the completed SolidWorks bracket design](bracket_design_2.SLDPRT)

---

## Discussion of Results

### Governing Design Requirement

After completing the calculations for all five features, I found that strength was the governing design requirement in every case.

Although stiffness was still an important consideration, the dimensions required to prevent yielding with a factor of safety of four were larger than the dimensions required to satisfy the maximum allowable deflection.

This meant that selecting dimensions based on the strength calculations also satisfied the stiffness requirements within the simplified models used for this assignment.

### Error Propagation

One thing I noticed throughout this assignment was how easily a change in one feature could affect the rest of the design.

For example, the diameter of Feature A influenced the width of Feature B. The thickness of Feature B and the length of Feature A then determined the overall depth of the bracket. That depth was used in the calculations for Features C, D and E.

An incorrect dimension early in the design could therefore affect several calculations and require changes to multiple features in SolidWorks.

I also experienced this during the modeling process when changing the original bracket dimensions caused problems with sketches that were created afterward.

### Sensitivity to Design Assumptions

The results of the calculations depend on the assumptions made about the loading conditions, material properties and geometry.

For example, if the load on Feature A were concentrated near the end of the cylinder instead of being evenly distributed, the maximum bending moment would increase. This would also increase the required diameter.

The assumption that both sides of the bracket carry an equal amount of force is also important. If the load were not centered, one side could experience a greater force than the other.

The simplified axial loading models do not account for all bending loads or stress concentrations at the connections between features. These effects would need to be investigated before the bracket could be considered ready for actual manufacturing and use.

---

## What I Learned

One of the biggest things I learned from this assignment was the importance of considering both strength and stiffness when designing a part. Before doing the calculations, it would have been easy to assume that a part was strong enough just because it looked thick enough in SolidWorks. Breaking the bracket down into individual features made it easier to understand how each section was loaded and what dimensions were actually needed.

I also learned how much the dimensions of one feature can affect the rest of the design. Since several of the calculations depended on dimensions selected in earlier calculations, making a mistake at the beginning could carry through the entire assignment. I experienced something similar in SolidWorks when changing the main bracket caused problems with features that were already created.

Another important thing I learned was that the minimum calculated dimension is not always the best dimension to use in the final design. Rounding dimensions upward can make the part easier to manufacture while also providing additional material. At the same time, adding too much unnecessary material can increase the weight of the part.

Overall, this assignment helped me better understand how the equations from statics and solid mechanics can be applied to an actual mechanical design. It also showed me why it is important to complete the calculations before finalizing the geometry in SolidWorks.

## Conclusion

A bracket was designed using Aluminum 6061-T6 and analyzed using simplified strength and stiffness calculations for five individual features.

The results showed that strength governed the selected dimensions for all five features under the assumed loading conditions. These dimensions were then used to develop a complete SolidWorks model of the bracket.

The model provides a preliminary design based on the hand calculations. Additional fit verification, combined loading analysis and manufacturing tolerances would be necessary before using the bracket in an actual application.
