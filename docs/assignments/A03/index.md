# A3 – Parametric Design and FEA

## Objective

The objective of this assignment was to design a parametric aluminum bar in SOLIDWORKS that would experience a specified axial deflection under a 400 lbf load. The bar dimensions were determined analytically and then evaluated using finite element analysis (FEA). The design was also evaluated for stress and factor of safety.

## Analyze

The bar was first analyzed using the axial deformation equation:

δ = FL / AE

Where:

- δ = axial deformation
- F = applied load
- L = length of the bar
- A = cross-sectional area
- E = elastic modulus

### Given Values

- Applied load = 400 lbf
- Initial diameter = 0.50 in
- Elastic modulus = 10,000,000 psi
- Required axial deflection = 0.009 in
- Material = 6061-T6 aluminum

### Initial Design Calculations

![Hand Calculations Page 1](calculations-1.png)

*Free body diagram and calculations used to determine the required bar length.*

![Hand Calculations Page 2](calculations-2.png)

*Von Mises stress conversion and factor of safety calculations.*

![Hand Calculations Page 3](calculations-3.png)

*Comparison of calculated and simulated deflection, along with the effect of a pin-hole stress concentration on the factor of safety.*


The cross-sectional area was calculated using the diameter of the bar.

A = πd² / 4

A = π(0.50 in)² / 4

A = 0.196350 in²

The axial deformation equation was rearranged to solve for the required length.

δ = FL / AE

δAE = FL

L = δAE / F

L = (0.009 in)(0.196350 in²)(10,000,000 psi) / (400 lbf)

L = 44.18 in

The calculated dimensions were then used to create the initial parametric model in SOLIDWORKS.

![Initial bar dimensions](doc1.png)

*Figure 1. Initial bar geometry using a 0.50 in diameter.*

![Initial bar model](doc2.png)

*Figure 2. Initial parametric bar model created in SOLIDWORKS.*

### Material Selection

The bar was assigned 6061-T6 aluminum in SOLIDWORKS. This material was selected for its mechanical properties and was used throughout the finite element analysis.

The material properties used in the simulation were:

- Elastic modulus = 69 GPa
- Yield strength = 275 MPa
- Poisson's ratio = 0.33
- Density = 2700 kg/m³

![Material properties](doc3.png)

*Figure 3. Material properties for 6061-T6 aluminum.*

### FEA Setup

A static study was created in SOLIDWORKS. One end of the bar was fixed while a 400 lbf axial load was applied to the opposite end. The bar was meshed and analyzed to determine the stress and displacement throughout the material.

![FEA setup](doc4.png)

*Figure 4. Initial model and simulation setup.*

### Initial FEA Results

The maximum von Mises stress obtained from the initial simulation was:

σ = 1.487 × 10^7 N/m²

σ = 14.87 MPa

![Initial stress results](doc5.png)

*Figure 5. Von Mises stress results for the initial bar design.*

The maximum resultant displacement was:

δ = 0.2286 mm

Converting to inches:

δ = 0.2286 / 25.4

δ = 0.00900 in

![Initial displacement results](doc6.png)

*Figure 6. Displacement results for the initial bar design.*

The displacement obtained from the simulation matched the required analytical displacement of 0.009 in.

### Initial Factor of Safety

The factor of safety against yielding was calculated using the yield strength of the material and the maximum von Mises stress obtained from the simulation.

FOS = Yield Strength / Maximum Stress

FOS = (275 MPa) / (14.87 MPa)

FOS = 18.49

The initial design had a factor of safety against yielding of approximately 18.49.

### Parametric Design Revision

The design was then modified by increasing the bar diameter from 0.50 in to 0.60 in. Since the required length depends on the cross-sectional area, increasing the diameter also increased the required length of the bar.

The revised cross-sectional area was calculated as follows:

A = πd² / 4

A = π(0.60 in)² / 4

A = 0.282743 in²

The revised length was calculated using the same axial deformation equation.

L = δAE / F

L = (0.009 in)(0.282743 in²)(10,000,000 psi) / (400 lbf)

L = 63.62 in

![Updated parametric equations](doc7.png)

*Figure 7. Updated global variables and equations for the 0.60 in diameter design.*

The dimensions of the model were updated to reflect the new diameter and calculated length.

![Updated bar model](doc8.png)

*Figure 8. Revised bar geometry.*

### Revised FEA Results

The revised design was evaluated using the same material, 400 lbf axial load, and fixed boundary condition.

The maximum von Mises stress obtained from the revised simulation was:

σ = 1.028 × 10^7 N/m²

σ = 10.28 MPa

![Revised stress results](doc9.png)

*Figure 9. Von Mises stress results for the revised bar design.*

The maximum resultant displacement was:

δ = 0.2288 mm

Converting to inches:

δ = 0.2288 / 25.4

δ = 0.009008 in

![Revised displacement results](doc10.png)

*Figure 10. Displacement results for the revised bar design.*

The revised design produced a displacement very close to the required displacement of 0.009 in.

### Revised Factor of Safety

FOS = Yield Strength / Maximum Stress

FOS = (275 MPa) / (10.28 MPa)

FOS = 26.75

The revised design had a factor of safety against yielding of approximately 26.75.

### Comparison of Results

| Parameter | Initial Design | Revised Design |
| --- | --- | --- |
| Diameter (in) | 0.50 | 0.60 |
| Length (in) | 44.18 | 63.62 |
| Cross-sectional area (in²) | 0.196350 | 0.282743 |
| Applied load (lbf) | 400 | 400 |
| Maximum stress (MPa) | 14.87 | 10.28 |
| Maximum displacement (mm) | 0.2286 | 0.2288 |
| Maximum displacement (in) | 0.00900 | 0.009008 |
| Factor of safety against yielding | 18.49 | 26.75 |


## Decide

The analytical calculations and FEA results were compared to evaluate both designs. Increasing the diameter from 0.50 in to 0.60 in increased the cross-sectional area and allowed the bar to be longer while maintaining approximately the same axial deflection.

The revised design also experienced less stress and had a higher factor of safety against yielding. Both designs produced displacement values close to the required 0.009 in. Based on these results, the revised design was acceptable for the axial loading and yielding conditions evaluated in this study.

## Communicate

A parametric 6061-T6 aluminum bar was successfully designed and evaluated using analytical calculations and SOLIDWORKS simulation. The model demonstrated how changing the diameter affects the required length of the bar while maintaining the target axial deflection. The FEA results were consistent with the analytical calculations and demonstrated the relationship between cross-sectional area, stress, length, and axial deformation.

### Design Files

[Download SOLIDWORKS Part File](Part1.SLDPRT)


### Reflection

One of the most difficult parts of this assignment was getting the parametric design to update correctly. When I changed the diameter from 0.50 in to 0.60 in, the calculated length also changed, but the actual dimensions of the model did not initially update the way I expected them to.

I also ran into an issue with the applied force because it was still associated with the previous geometry. This caused some of the initial simulation results to be incorrect. I had to go back through the equations, dimensions, and simulation setup to figure out what was causing the problem. After correcting the dimensions and the applied load, I was able to obtain results that were consistent with the analytical calculations.

What I learned from this assignment was that changing a global variable does not necessarily mean everything in the model will update correctly. It's important to make sure the actual dimensions are linked to the equations and that the loads and boundary conditions are still applied correctly after making changes. Although this took longer than I expected, it helped me better understand parametric modeling and how useful it can be when making design changes.


