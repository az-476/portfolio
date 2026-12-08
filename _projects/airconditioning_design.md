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

The goal of this project was to redesign the air-conditioning system for an automobile that had previously been using Refrigerant-134a for the cooling fluid.

First, brief background research was conducted on the design process and principles that dictate refrigeration vapor-compression cycle analysis. Fundamentally, refrigeration cycles apply a cooling effect by taking heat into the refrigerant from a low temperature source (not an infinite cold "reservoir" technically) at the evaporator, and with work in to the compressor (isentropic assumption, with adjustments given compressor efficiency values), raises pressure and temperature and rejects heat to a high temperature reservoir at the condenser. Finally the isenthalpic expansion valve lowers the temperature.

![media01](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media01.png)
![media02](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media02.png)

A number of parameters are specified, dictating an analysis based on these fixed design requirements. The requirements for the air conditioning system constrain quite importantly the evaporator cooling capacity at 6.50 kW. Since we do not want to lose any of our cooling capacity when changing the refrigerant used, maintaining this design point is very important. other parameters constrained include the evaporator and condenser saturation temperatures, the compressor isentropic efficiency, and the behavior of the compressor and condenser with 0K inlet superheat and outlet subcooling, respectively, and our assumed isenthalpic expansion valve. 

![media04](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media04.png)
![media03](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media03.png)
![media05](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media05.png)

The R-1234yf analysis and final performance value comparisons given these design requirements and desired performance calculations are completed below. For efficiency and modularity in calculations, in the case that any other refrigerants were to be used and compared against either R-134a or R-1234yf, a spreadsheet, using Google Sheets, was created to rapidly calculate the % change between the hand-calculated refrigeration cycle's state and overall performance values.

Based on the results, changing refrigerant may require changes to the compressor and expansion valve despite cooling capacity and evaporator temperature remaining unchanged due to the decreased volumetric flow rates calculated. Since the compressor displacement is lower when using R-1234yf, a physically smaller compressor that also requires more work input (as seen in the spreadsheet calculations) would have to balance reducing the size but also providing more power (perhaps a faster spinning dynamic pump with greater RPM, which introduces it's own engineering challenges like balancing to prevent dangerous vibrational frequencies, structural loads on the pump, and perhaps specific cooling concerns).

![media06](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media06.png)
![media07](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media07.png)
![media09](https://raw.githubusercontent.com/az-476/portfolio/main/assets/images/media09.png)


