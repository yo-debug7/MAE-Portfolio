---
layout: project
title: Automotive Air-Conditioning System Redesign
description: Thermodynamic analysis and performance comparison of R-134a and R-1234yf automotive refrigeration systems.
technologies:
  - Thermodynamic Analysis
  - Vapor-Compression Refrigeration
  - Refrigerant Property Tables
  - Microsoft Excel
featured: false
image: /assets/images/automotive-ac-system.jpg
imagealt: Schematic of an automotive vapor-compression refrigeration system showing the compressor, condenser, expansion valve, and evaporator
---

## Project Overview

As part of Cornell University's MAE 2210 Thermodynamics course, I analyzed the conversion of an automotive air-conditioning system from R-134a to R-1234yf refrigerant.

The objective was to maintain the same evaporator cooling capacity and operating temperatures while evaluating how the change in refrigerant affects system performance, energy consumption, and component requirements.

The project involved applying the first and second laws of thermodynamics, evaluating saturated and superheated refrigerant properties, analyzing compressor efficiency, and comparing the performance of two vapor-compression refrigeration systems.

## System Description and Design Requirements

The system consists of four primary components:

1. **Compressor:** Increases refrigerant pressure and enthalpy through mechanical work input.
2. **Condenser:** Rejects heat to the surroundings, converting refrigerant vapor into saturated liquid.
3. **Expansion Valve:** Reduces refrigerant pressure through an isenthalpic throttling process.
4. **Evaporator:** Absorbs heat from the vehicle interior, vaporizing the refrigerant before it returns to the compressor.

The refrigerant follows the cycle:

**1 → 2 → 3 → 4 → 1**

Both refrigerants were evaluated under identical operating requirements.

| Design Parameter | Value |
|---|---|
| Evaporator Cooling Capacity | 6.50 kW |
| Evaporator Saturation Temperature | 5°C |
| Condenser Saturation Temperature | 50°C |
| Compressor Inlet Superheat | 0 K |
| Condenser Outlet Subcooling | 0 K |
| Compressor Isentropic Efficiency | 75% |
| Expansion Valve | Isenthalpic |

The analysis assumes steady-state operation, negligible pressure losses, and negligible kinetic and potential energy changes.

---

## Part A — R-1234yf Operating Pressures

Using the R-1234yf saturated-temperature property table, I determined the evaporator and condenser pressures at their specified saturation temperatures.

### Evaporator Pressure

At the evaporator saturation temperature of 5°C:

$$
P_1=P_4=P_{sat}(5^\circ C)
$$

$$
P_1=P_4=3.7308\text{ bar}
$$

### Condenser Pressure

At the condenser saturation temperature of 50°C:

$$
P_2=P_3=P_{sat}(50^\circ C)
$$

$$
P_2=P_3=13.023\text{ bar}
$$

### Compressor Pressure Ratio

The compressor pressure ratio was calculated using:

$$
r_p=\frac{P_{out}}{P_{in}}=\frac{P_2}{P_1}
$$

$$
r_p=\frac{13.023}{3.7308}
$$

$$
\boxed{r_p=3.4907}
$$

The original R-134a system had a pressure ratio of approximately 3.64.

Therefore, the R-1234yf system operates with a slightly smaller compressor pressure ratio.

---

## Part B — Thermodynamic State Analysis

I used the R-1234yf saturation and superheated-vapor property tables to determine the enthalpy, entropy, specific volume, and phase of the refrigerant throughout the cycle.

### State 1 — Compressor Inlet

The refrigerant enters the compressor as saturated vapor at 5°C.

From the saturated-temperature table:

$$
h_1=h_g(5^\circ C)=366.52\text{ kJ/kg}
$$

$$
s_1=s_g(5^\circ C)=1.5987\text{ kJ/(kg·K)}
$$

$$
v_1=v_g(5^\circ C)=0.0482\text{ m}^3\text{/kg}
$$

### State 3 — Condenser Outlet

The refrigerant leaves the condenser as saturated liquid at 50°C.

From the saturated-temperature table:

$$
h_3=h_f(50^\circ C)=269.85\text{ kJ/kg}
$$

### State 4 — Expansion-Valve Outlet

The expansion valve is modeled as an isenthalpic device.

Therefore:

$$
h_4=h_3
$$

$$
h_4=269.85\text{ kJ/kg}
$$

To determine the quality at the expansion-valve outlet, I used the saturated-mixture relationship:

$$
h_4=h_f+x_4(h_g-h_f)
$$

Rearranging:

$$
x_4=\frac{h_4-h_f}{h_g-h_f}
$$

Using the saturated properties at 5°C:

$$
x_4=\frac{269.85-206.51}{366.52-206.51}
$$

$$
\boxed{x_4=0.3959}
$$

The refrigerant exits the expansion valve as a liquid-vapor mixture containing approximately 39.59% vapor by mass.

### State 2s — Ideal Compressor Outlet

The ideal compressor was modeled as isentropic:

$$
s_{2s}=s_1
$$

$$
s_{2s}=1.5987\text{ kJ/(kg·K)}
$$

At the condenser pressure of 13.023 bar, the saturation properties at 50°C are:

$$
s_f=1.2312\text{ kJ/(kg·K)}
$$

$$
s_g=1.6092\text{ kJ/(kg·K)}
$$

Since:

$$
s_f<s_{2s}<s_g
$$

the ideal compressor outlet lies within the liquid-vapor saturation region.

The quality was calculated using:

$$
x_{2s}=\frac{s_{2s}-s_f}{s_g-s_f}
$$

$$
x_{2s}=\frac{1.5987-1.2312}{1.6092-1.2312}
$$

$$
\boxed{x_{2s}=0.9722}
$$

Using the saturated-mixture enthalpy equation:

$$
h_{2s}=h_f+x_{2s}(h_g-h_f)
$$

$$
h_{2s}=269.85+(0.9722)(122.13)
$$

$$
\boxed{h_{2s}=388.587\text{ kJ/kg}}
$$

### State 2 — Actual Compressor Outlet

The actual compressor operates at an isentropic efficiency of 75%.

The compressor efficiency relationship is:

$$
\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}
$$

Rearranging to solve for the actual outlet enthalpy:

$$
h_2=h_1+\frac{h_{2s}-h_1}{\eta_c}
$$

Substituting:

$$
h_2=366.52+\frac{388.587-366.52}{0.75}
$$

$$
\boxed{h_2=395.943\text{ kJ/kg}}
$$

The actual compressor outlet is superheated vapor because its enthalpy exceeds that of saturated vapor at the condenser pressure.

### Complete R-1234yf State Table

| State | Pressure (bar) | Temperature / Phase | Enthalpy (kJ/kg) | Additional Properties |
|---|---:|---|---:|---|
| 1 | 3.7308 | 5°C, saturated vapor | 366.52 | s = 1.5987, v = 0.0482 |
| 2s | 13.023 | 50°C, saturated mixture | 388.587 | s = 1.5987, x = 0.9722 |
| 2 | 13.023 | Superheated vapor | 395.943 | Actual compressor outlet |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 | x = 0 |
| 4 | 3.7308 | 5°C, saturated mixture | 269.85 | x = 0.3959 |

Entropy is expressed in kJ/(kg·K), specific volume in m³/kg, and quality is dimensionless.

The ideal state 2s is used to evaluate compressor efficiency. The actual cycle follows states 1 → 2 → 3 → 4 → 1.

---

## Part C — R-1234yf System Performance

Using the calculated thermodynamic states, I applied steady-flow energy balances to determine the refrigeration effect, mass flow rate, compressor power, cooling COP, condenser heat rejection, and inlet volumetric flow.

### 1. Refrigeration Effect

The refrigeration effect per unit mass is:

$$
q_e=h_1-h_4
$$

Substituting:

$$
q_e=366.52-269.85
$$

$$
\boxed{q_e=96.67\text{ kJ/kg}}
$$

### 2. Refrigerant Mass Flow Rate

The required cooling capacity is:

$$
\dot Q_e=6.50\text{ kW}
$$

Using:

$$
\dot Q_e=\dot m q_e
$$

Rearranging:

$$
\dot m=\frac{\dot Q_e}{q_e}
$$

$$
\dot m=\frac{6.50}{96.67}
$$

$$
\boxed{\dot m=0.06724\text{ kg/s}}
$$

### 3. Compressor Power

The compressor power input is:

$$
\dot W_{c,in}=\dot m(h_2-h_1)
$$

Substituting:

$$
\dot W_{c,in}=(0.06724)(395.943-366.52)
$$

$$
\boxed{\dot W_{c,in}=1.9784\text{ kW}}
$$

The compressor requires positive work input. Under the work-by-system sign convention, the signed work transfer is negative.

### 4. Cooling Coefficient of Performance

The refrigeration COP is:

$$
COP_R=\frac{\dot Q_e}{\dot W_{c,in}}
$$

$$
COP_R=\frac{6.50}{1.9784}
$$

$$
\boxed{COP_R=3.2855}
$$

### 5. Condenser Heat Rejection

From the overall refrigeration-cycle energy balance:

$$
\dot Q_c=\dot Q_e+\dot W_{c,in}
$$

$$
\dot Q_c=6.50+1.9784
$$

$$
\boxed{\dot Q_c=8.4784\text{ kW}}
$$

### 6. Compressor Inlet Volumetric Flow Rate

The compressor inlet volumetric flow rate is:

$$
\dot V_1=\dot m v_1
$$

Using the rounded values from the calculation:

$$
\dot V_1=(0.06724)(0.0482)
$$

$$
\dot V_1\approx0.00324\text{ m}^3\text{/s}
$$

Converting to cubic meters per hour:

$$
\dot V_1=\dot V_1(\text{m}^3/\text{s})(3600)
$$

$$
\boxed{\dot V_1=11.664\text{ m}^3\text{/h}}
$$

### R-1234yf Performance Summary

| Performance Metric | Result |
|---|---:|
| Refrigeration Effect | 96.67 kJ/kg |
| Refrigerant Mass Flow Rate | 0.06724 kg/s |
| Compressor Power Input | 1.9784 kW |
| Cooling COP | 3.2855 |
| Condenser Heat Rejection | 8.4784 kW |
| Compressor Inlet Volumetric Flow | 11.664 m³/h |
| Compressor Pressure Ratio | 3.4907 |

---

## Part D — Refrigerant Conversion Evaluation

I compared the R-1234yf results against the supplied R-134a baseline to evaluate the effects of refrigerant conversion.

### Performance Comparison

| Performance Metric | R-134a | R-1234yf |
|---|---:|---:|
| Evaporator Pressure (bar) | 3.626 | 3.7308 |
| Condenser Pressure (bar) | 13.189 | 13.023 |
| Compressor Pressure Ratio | 3.64 | 3.4907 |
| Refrigeration Effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant Mass Flow Rate (kg/s) | 0.05031 | 0.06724 |
| Actual Compressor Discharge Enthalpy (kJ/kg) | 286.22 | 395.943 |
| Compressor Power (kW) | 1.79 | 1.9784 |
| Cooling COP | 3.63 | 3.2855 |
| Condenser Heat Rejection (kW) | 8.29 | 8.4784 |
| Compressor Inlet Volume Flow (m³/h) | 10.19 | 11.664 |

The discharge enthalpies are listed for completeness. Absolute enthalpy values should not be used alone to compare performance between different refrigerants; enthalpy differences are the relevant quantities.

### 1. Refrigerant Mass Flow Change

Percentage change was calculated using:

$$
\%\Delta=\frac{\text{new}-\text{old}}{\text{old}}\times100
$$

$$
\%\Delta\dot m=
\frac{0.06724-0.05031}{0.05031}\times100
$$

$$
\boxed{\%\Delta\dot m=+33.65\%}
$$

The R-1234yf system requires a greater refrigerant mass flow to maintain the same cooling capacity because it absorbs less heat per kilogram during evaporation.

### 2. Compressor Inlet Volumetric Flow Change

$$
\%\Delta\dot V=
\frac{11.664-10.19}{10.19}\times100
$$

$$
\boxed{\%\Delta\dot V=+14.47\%}
$$

### 3. Required Compressor Displacement

The compressor inlet volume flow is related to compressor displacement by:

$$
\dot V_1=\eta_vV_dN
$$

Assuming identical rotational speed and volumetric efficiency for both refrigerants:

$$
\frac{V_{d,yf}}{V_{d,134a}}=
\frac{\dot V_{1,yf}}{\dot V_{1,134a}}
$$

$$
\frac{V_{d,yf}}{V_{d,134a}}=
\frac{11.664}{10.19}
$$

$$
\boxed{\frac{V_{d,yf}}{V_{d,134a}}=1.1447}
$$

The required compressor displacement increases by approximately **14.47%**.

### 4. Compressor Power Change

$$
\%\Delta\dot W_c=
\frac{1.9784-1.79}{1.79}\times100
$$

$$
\boxed{\%\Delta\dot W_c=+10.53\%}
$$

The R-1234yf system requires greater compressor power under the specified operating conditions.

### 5. Cooling COP Change

$$
\%\Delta COP=
\frac{3.2855-3.63}{3.63}\times100
$$

$$
\boxed{\%\Delta COP=-9.49\%}
$$

The R-1234yf system has a lower cooling coefficient of performance because more compressor work is required for the same cooling capacity.

### 6. Condenser Heat-Rejection Change

$$
\%\Delta\dot Q_c=
\frac{8.4784-8.29}{8.29}\times100
$$

$$
\boxed{\%\Delta\dot Q_c=+2.27\%}
$$

The redesigned system requires slightly greater condenser heat rejection.

### 7. Operating Pressure Changes

Evaporator pressure:

$$
\Delta P_e=3.7308-3.626
$$

$$
\boxed{\Delta P_e=+0.1048\text{ bar}}
$$

Condenser pressure:

$$
\Delta P_c=13.023-13.189
$$

$$
\boxed{\Delta P_c=-0.166\text{ bar}}
$$

The new refrigerant operates at a slightly higher evaporator pressure and lower condenser pressure compared with R-134a.

### 8. Engineering Implications

The refrigerant conversion introduces several changes to the system despite maintaining the same cooling capacity and saturation temperatures.

**Compressor Requirements**

The R-1234yf system requires a greater refrigerant mass flow rate and approximately 14.47% higher compressor inlet volumetric flow.

At the same compressor speed and volumetric efficiency, this translates to a corresponding increase in required compressor displacement.

Compressor power also increases by approximately 10.53%.

**Expansion Valve Requirements**

The expansion valve must accommodate the higher refrigerant mass flow rate while maintaining the required pressure difference.

The altered pressure conditions and flow requirements may therefore require a change in valve sizing or calibration.

**Condenser Requirements**

The condenser must reject approximately 2.27% more heat than the original system.

This increases the thermal load on the condenser even though the required evaporator cooling capacity remains unchanged.

**System Efficiency**

The cooling COP decreases by approximately 9.49%, indicating that the R-1234yf system requires more compressor work per unit of cooling under the specified conditions.

---

## Engineering Conclusions

The analysis demonstrated that replacing R-134a with R-1234yf changes several important operating and design requirements of an automotive air-conditioning system.

Although both refrigerants were evaluated at the same evaporator temperature, condenser temperature, and cooling capacity, differences in thermodynamic properties resulted in:

- A 33.65% increase in required refrigerant mass flow.
- A 14.47% increase in compressor inlet volumetric flow and required compressor displacement.
- A 10.53% increase in compressor power.
- A 9.49% decrease in cooling COP.
- A 2.27% increase in condenser heat rejection.

These results indicate that refrigerant conversion is not simply a matter of replacing the working fluid. Changes in refrigerant properties can affect compressor sizing, expansion-valve requirements, heat-exchanger loads, and overall system efficiency.

The project reinforced the importance of thermodynamic property evaluation, steady-flow energy balances, isentropic efficiency, and comparative performance analysis in the design and modification of thermal systems.

## Technical Skills Applied

- First and second laws of thermodynamics
- Steady-flow energy balances
- Vapor-compression refrigeration-cycle analysis
- Saturated and superheated refrigerant property tables
- Liquid-vapor quality and phase determination
- Isentropic compressor efficiency
- Refrigeration coefficient of performance
- Compressor volumetric flow and displacement analysis
- Engineering performance comparison
