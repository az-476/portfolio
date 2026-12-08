---
layout: project
title: Air Conditioning Design
description: A simple design comparison between r134a and r1234yf for automobile air conditioning.
technologies:
  - First Principles Analysis
  - Thermodynamics
featured: false   # change to true to always show this project on your home page
image: /assets/images/air_condition_logo.jpg
imagealt: Illustration of a simple air conditioner.
---

The goal of this project was to design a lightweight pedestrian truss bridge to help the Ithaca community with safely crossing over a gorge, while also keeping the project itself economical for the company funding the Bill of Materials. A number of different materials were studied in order to choose whichever was appropriate for the relevant loading conditions and failure modes, while still being economical by reducing overall weight of the truss. In analyzing both the distributed traffic load with the dead load of the truss, the beams which transmit this load to the pins are also analyzed with this additional dead load considered. 

It is found that for the chosen Pratt Truss configuration with the number of selected members and estimated dead weight contributions, induced bending moments for the z-axis I-beams will not be of concern and thus a S75x8.5 can be chosen. Furthermore, it is also found that for truss members, which are chosen to be of circular cross section for cost effectiveness without compromising strength, tensile members should be of 17mm in diameter to protect against tensile yield and compressive members should be of 48mm to protect against buckling and reaching the critical load.

The designs constraints for the bridge were as follows:
- Bridge Span: 12 Meters
- Bridge Height: 2-3 Meters
- Bridge Width: 2 Meters
- Max Traffic Load: 30000 Newtons
- Minimum Safety Factor: 2
- Max Vertical Deflection: 0.025 Meters
- Support Types: Pins & Rollers
- Structural Configuration: A pin-jointed truss with symmetric about the bridge center line

![media1](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media1.jpeg)

*Note: All Appendices references are in Statics and Mechanics of Materials by Ferdinand P. Beer*

The initial task was to learn more generally about truss design from scratch, therefore some time was spent some time researching real world truss bridges, especially more historic bridges (as well as why they are statistically less common in modern bridge infrastructure with the higher popularity of cable, suspension, and cantilever bridges). Simple 2D sketches and very minimalistic 3D sketches to get an idea of what the truss may look like.

It was decided that the supports along the z-axis and the supports along the x-axis (see bottom left of above sketch for coordinate system axes) would be of opposite types (one roller, one pinned), so the analysis of the planar truss for global equilibrium and the bending of the z-axis beams would not require statically-indeterminate methods. No horizontal loads need to be taken by the bridge, so this is a reasonable choice.

Time was spent investigating which pins of the truss would feel the external force per respective planar side of the two-truss-bridge, and how the support reactions at z-axis-beams 1 and 7 would cause different bending-moment curves in later analysis using VM-diagrams through section cuts and subsequent analysis, as opposed to z-axis-beams 2, 3, 4, 5, and 6, which were only subjected to the "pin-like" reaction force of the truss pins to maintain static equilibrium. Additionally, different types of truss configurations were considered suhc as the Howe Truss, Pratt Truss, and others. In particular, the Howe Truss suffers in having it's vertical members in tension while the diagonal (longer) members are in compression, and therefore the longer members must resist failure due to buckling. This causes these compressed-members to be thicker, making the bridge heavier and failing to meet our design criteria.

Ultimately, a 7-lower-node (and subsequent 7-z-axis-beam config for load transfer to each pin on the two planar trusses on either side of the bridge), in the traditional Pratt Truss configuration was chosen, with inner vertical members in compression for the most part and inner diagonal members in tension.

![media2](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media2.jpeg)

The truss was analyzed after establishing this initial architecture in a methodical approach. First, a rough order-of-magnitude calculation was conducted to establish what contribution the dead load of the truss would have. While in typical statics & mechanics of materials textbook problems we do not consider the weight of the members themselves in structural design, in the real world with far more complex relations between members, the dead load can have non-trivial consequences on things like beam bending, truss deflection, and additional tensile or compressive loads and stresses. Therefore, Euler's critical load formula is used as denoted by "P_cr" in the equation bank on top right. Rearranging the 2nd Moment of Area equation and assuming a rough maximum compressive load of 12 kN with our applied FoS of 2, a diameter of 0.03m is approximated for the compressive members. Through a similar process, 0.029m diameter is approximated for the truss members in tension. using the density of structural steel (further discussion on material trades below), and the quantity of diagonal and horizontal/vertical members, the estimated weight of dead load was 2.4 kN per planar truss, and so instead of 15 kN of vertical traffic load distributed across the 5-non-supported pins of the truss, approximately 17.25 kN of vertical load be distributed across the pins. It is of note that this calculation simplifies all diagonal members as in compressive and all non-diagonal-members as in tension, so as to provide the most conservative estimate.

The truss is then analyzed with a global FBD to solve for the reactions at pinned support A and roller support B. While the equilibrium equations for the sum of forces in the Y will yield the same solution, by the design requirement of symmetry, we can split the total vertical load evenly between the two supports, providing A_y = 8.625 kN, and B_y = 8.625 kN. Then the loading configuration for beams 1 and 7, and 2, 3, 4, 5, 6 are established.

![media3](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media3.jpeg)

Material trades were made using Appendix C. The table shows what materials were considered and the criterion for choosing a material. Typically lower density materials were favored, especially where strength was not a major issue. In the case of the truss, structural steel was chosen despite the superior tensile yield strength of 2014-T6 Aluminum (which otherwise has become the material selected for the z-axis-beams), as 2014-T6 has a 62.5% lower Modulus of Elasticity, and therefore will struggle with maintaining design requirements without including additional bracing members for the truss members under compressive loads, to resist buckling.

The beam was sectioned and the maximum bending moments were analyzed in each of the loading configurations of the z-axis-beams. Section modulus was calculated and Appendix D was referenced to choose a suitable I-Beam. It was found that due to the very low width ("span" in the case of the z-axis-beams), the bending moment was not significant enough to require an I-beam section with any particularly large thickness, width, or depth. Therefore, the most suitable flange was chosen to be S75x8.5.

![media4](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media4.jpeg)

The method of joints was used to analyze all internal forces on the truss members, and structural steel was used to compare the tensile and compressive stresses to their respective failure modes. It was therefore found that the minimum diameter for the tensile members should be at least 0.017m and the minimum diameter for the compressive members, under buckling loads, should be 0.048 meters. It is of note that during the method of joints analysis of the truss, it is found that the maximum compressive stress is 15.5 kN, which is higher than our intuitive-engineering-guess of 12 kN made when estimating the dead weight of the truss. A factor of safety of 4 is used, which passes the minimum factor of safety of 2 initially required by the design, without significantly sacrificing weight savings, as utilizing a factor of safety of 2 did not result in significant diametric difference.

The maximum vertical deflection of the truss was solved for to be 6.9mm at point E, the centerline of the planar truss. This analysis was conducted using an online tool, trussanalysis.com. Alternatively, virtual work methods may be used to hand calculate the point deflection of the truss at the centerline point (once again, Point E). Trussanalysis.com was the only tool used in this design project.

