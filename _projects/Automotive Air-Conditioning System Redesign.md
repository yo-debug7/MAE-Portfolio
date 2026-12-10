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
image: /assets/images/function-graph.png
imagealt: Graph illustrating the automotive air-conditioning thermodynamics project
permalink: /projects/automotive-air-conditioning-system-redesign/
---

## Project Overview

As part of Cornell University's MAE 2210 Thermodynamics course, I analyzed the conversion of an automotive air-conditioning system from R-134a to R-1234yf refrigerant.

The objective was to maintain the same evaporator cooling capacity and operating temperatures while evaluating how refrigerant selection affects system performance, energy consumption, and component requirements.

The analysis applied the first and second laws of thermodynamics, saturated and superheated refrigerant property tables, isentropic compressor efficiency, and steady-flow energy balances.

## System Description

The vapor-compression refrigeration cycle consists of four components:

1. **Compressor:** Increases refrigerant pressure through mechanical work input.
2. **Condenser:** Rejects heat to the surroundings and condenses vapor into saturated liquid.
3. **Expansion Valve:** Reduces refrigerant pressure through an isenthalpic throttling process.
4. **Evaporator:** Absorbs heat from the vehicle interior and vaporizes the refrigerant.

The refrigerant follows the cycle **1 → 2 → 3 → 4 → 1**.

### Design Requirements

| Parameter | Value |
|---|---|
| Evaporator Cooling Capacity | 6.50 kW |
| Evaporator Saturation Temperature | 5°C |
| Condenser Saturation Temperature | 50°C |
| Compressor Inlet Superheat | 0 K |
| Condenser Outlet Subcooling | 0 K |
| Compressor Isentropic Efficiency | 75% |
| Expansion Valve | Isenthalpic |

The analysis assumes steady-state operation, negligible pressure losses, and negligible changes in kinetic and potential energy.

---

## Part A — R-1234yf Operating Pressures

### Evaporator Pressure

Using the saturated-temperature property table at 5°C:

$$
P_1=P_4=P_{\mathrm{sat}}(5^\circ\mathrm{C})
$$

$$
\boxed{P_1=P_4=3.7308\ \mathrm{bar}}
$$

### Condenser Pressure

At 50°C:

$$
P_2=P_3=P_{\mathrm{sat}}(50^\circ\mathrm{C})
$$

$$
\boxed{P_2=P_3=13.023\ \mathrm{bar}}
$$

### Compressor Pressure Ratio

$$
r_p=\frac{P_{\mathrm{out}}}{P_{\mathrm{in}}}
=\frac{P_2}{P_1}
$$

$$
r_p=\frac{13.023}{3.7308}
$$

$$
\boxed{r_p=3.4907}
$$

The original R-134a system had a compressor pressure ratio of approximately 3.64, indicating that the R-1234yf system operates with a slightly lower pressure ratio.

---

## Part B — Thermodynamic State Analysis

I used R-1234yf saturation and superheated-vapor property tables to determine the enthalpy, entropy, specific volume, and phase of the refrigerant throughout the cycle.

### State 1 — Compressor Inlet

The refrigerant enters the compressor as saturated vapor at 5°C.

From the R-1234yf saturated-temperature table:

$$
h_1=h_g(5^\circ\mathrm{C})
$$

$$
\boxed{h_1=366.52\ \mathrm{kJ/kg}}
$$

$$
s_1=s_g(5^\circ\mathrm{C})
$$

$$
\boxed{s_1=1.5987\ \mathrm{kJ/(kg\cdot K)}}
$$

$$
v_1=v_g(5^\circ\mathrm{C})
$$

$$
\boxed{v_1=0.0482\ \mathrm{m^3/kg}}
$$

### State 3 — Condenser Outlet

The refrigerant leaves the condenser as saturated liquid at 50°C.

$$
h_3=h_f(50^\circ\mathrm{C})
$$

$$
\boxed{h_3=269.85\ \mathrm{kJ/kg}}
$$

### State 4 — Expansion-Valve Outlet

The expansion valve is modeled as an isenthalpic device.

$$
h_4=h_3
$$

$$
\boxed{h_4=269.85\ \mathrm{kJ/kg}}
$$

The outlet quality is calculated using the saturated-mixture enthalpy relationship:

$$
h_4=h_f+x_4(h_g-h_f)
$$

Rearranging:

$$
x_4=\frac{h_4-h_f}{h_g-h_f}
$$

Using saturated properties at 5°C:

$$
x_4=\frac{269.85-206.51}{366.52-206.51}
$$

$$
\boxed{x_4=0.3959}
$$

The refrigerant exits the expansion valve as a liquid-vapor mixture containing approximately 39.59% vapor by mass.

### State 2s — Ideal Compressor Outlet

The ideal compressor is modeled as isentropic:

$$
s_{2s}=s_1
$$

$$
\boxed{s_{2s}=1.5987\ \mathrm{kJ/(kg\cdot K)}}
$$

At the condenser pressure, the saturation properties are:

$$
s_f=1.2312\ \mathrm{kJ/(kg\cdot K)}
$$

$$
s_g=1.6092\ \mathrm{kJ/(kg\cdot K)}
$$

Since:

$$
s_f<s_{2s}<s_g
$$

the ideal compressor outlet lies inside the liquid-vapor saturation region.

Its quality is determined by:

$$
x_{2s}=\frac{s_{2s}-s_f}{s_g-s_f}
$$

$$
x_{2s}=\frac{1.5987-1.2312}{1.6092-1.2312}
$$

$$
\boxed{x_{2s}=0.9722}
$$

The ideal compressor discharge enthalpy is:

$$
h_{2s}=h_f+x_{2s}(h_g-h_f)
$$

$$
h_{2s}=269.85+(0.9722)(122.13)
$$

$$
\boxed{h_{2s}=388.587\ \mathrm{kJ/kg}}
$$

### State 2 — Actual Compressor Outlet

The compressor operates at an isentropic efficiency of 75%.

$$
\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}
$$

Rearranging:

$$
h_2=h_1+\frac{h_{2s}-h_1}{\eta_c}
$$

Substituting:

$$
h_2=366.52+\frac{388.587-366.52}{0.75}
$$

$$
\boxed{h_2=395.943\ \mathrm{kJ/kg}}
$$

The actual compressor discharge is superheated vapor.

### Complete R-1234yf State Table

| State | Pressure (bar) | Temperature / Phase | Enthalpy (kJ/kg) | Additional Properties |
|---|---:|---|---:|---|
| 1 | 3.7308 | 5°C, Saturated Vapor | 366.52 | s = 1.5987, v = 0.0482 |
| 2s | 13.023 | 50°C, Saturated Mixture | 388.587 | s = 1.5987, x = 0.9722 |
| 2 | 13.023 | Superheated Vapor | 395.943 | Actual Compressor Outlet |
| 3 | 13.023 | 50°C, Saturated Liquid | 269.85 | x = 0 |
| 4 | 3.7308 | 5°C, Saturated Mixture | 269.85 | x = 0.3959 |

Entropy values are expressed in kJ/(kg·K), specific volume in m³/kg, and quality is dimensionless.

---

## Part C — R-1234yf System Performance

### 1. Refrigeration Effect

$$
q_e=h_1-h_4
$$

$$
q_e=366.52-269.85
$$

$$
\boxed{q_e=96.67\ \mathrm{kJ/kg}}
$$

### 2. Refrigerant Mass Flow Rate

The required evaporator cooling capacity is 6.50 kW.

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
\boxed{\dot m=0.06724\ \mathrm{kg/s}}
$$

### 3. Compressor Power

$$
\dot W_{c,\mathrm{in}}=\dot m(h_2-h_1)
$$

$$
\dot W_{c,\mathrm{in}}
=(0.06724)(395.943-366.52)
$$

$$
\boxed{\dot W_{c,\mathrm{in}}=1.9784\ \mathrm{kW}}
$$

The positive value represents compressor power input. Under the work-by-system sign convention, signed compressor work is negative.

### 4. Cooling Coefficient of Performance

$$
COP_R=\frac{\dot Q_e}{\dot W_{c,\mathrm{in}}}
$$

$$
COP_R=\frac{6.50}{1.9784}
$$

$$
\boxed{COP_R=3.2855}
$$

### 5. Condenser Heat Rejection

$$
\dot Q_c=\dot Q_e+\dot W_{c,\mathrm{in}}
$$

$$
\dot Q_c=6.50+1.9784
$$

$$
\boxed{\dot Q_c=8.4784\ \mathrm{kW}}
$$

### 6. Compressor Inlet Volumetric Flow Rate

$$
\dot V_1=\dot m v_1
$$

$$
\dot V_1=(0.06724)(0.0482)
$$

$$
\dot V_1\approx0.00324\ \mathrm{m^3/s}
$$

Converting to cubic meters per hour:

$$
\dot V_1=0.00324(3600)
$$

$$
\boxed{\dot V_1=11.664\ \mathrm{m^3/h}}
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

The enthalpy values are listed for completeness. Performance comparisons between refrigerants should use enthalpy differences rather than comparing absolute enthalpy values directly.

### 1. Refrigerant Mass Flow Change

$$
\%\Delta=\frac{\mathrm{New}-\mathrm{Old}}{\mathrm{Old}}\times100
$$

$$
\%\Delta\dot m
=\frac{0.06724-0.05031}{0.05031}\times100
$$

$$
\boxed{\%\Delta\dot m=+33.65\%}
$$

R-1234yf requires greater refrigerant circulation because its refrigeration effect per unit mass is lower.

### 2. Compressor Inlet Volumetric Flow Change

$$
\%\Delta\dot V
=\frac{11.664-10.19}{10.19}\times100
$$

$$
\boxed{\%\Delta\dot V=+14.47\%}
$$

### 3. Required Compressor Displacement

The compressor inlet volumetric flow is related to compressor displacement by:

$$
\dot V_1=\eta_vV_dN
$$

Assuming unchanged compressor speed and volumetric efficiency:

$$
\frac{V_{d,yf}}{V_{d,134a}}
=\frac{\dot V_{1,yf}}{\dot V_{1,134a}}
$$

$$
\frac{V_{d,yf}}{V_{d,134a}}
=\frac{11.664}{10.19}
$$

$$
\boxed{\frac{V_{d,yf}}{V_{d,134a}}=1.1447}
$$

The required compressor displacement increases by approximately **14.47%**.

### 4. Compressor Power Change

$$
\%\Delta\dot W_c
=\frac{1.9784-1.79}{1.79}\times100
$$

$$
\boxed{\%\Delta\dot W_c=+10.53\%}
$$

### 5. Cooling COP Change

$$
\%\Delta COP
=\frac{3.2855-3.63}{3.63}\times100
$$

$$
\boxed{\%\Delta COP=-9.49\%}
$$

### 6. Condenser Heat-Rejection Change

$$
\%\Delta\dot Q_c
=\frac{8.4784-8.29}{8.29}\times100
$$

$$
\boxed{\%\Delta\dot Q_c=+2.27\%}
$$

### 7. Operating Pressure Changes

Evaporator pressure:

$$
\Delta P_e=3.7308-3.626
$$

$$
\boxed{\Delta P_e=+0.1048\ \mathrm{bar}}
$$

Condenser pressure:

$$
\Delta P_c=13.023-13.189
$$

$$
\boxed{\Delta P_c=-0.166\ \mathrm{bar}}
$$

### 8. Engineering Implications

**Compressor Requirements**

The R-1234yf system requires approximately 33.65% greater refrigerant mass flow and 14.47% greater inlet volumetric flow.

Assuming unchanged compressor speed and volumetric efficiency, the compressor requires a corresponding increase in displacement.

The required compressor power increases by approximately 10.53%.

**Expansion Valve Requirements**

The expansion valve must accommodate the increased refrigerant mass flow while maintaining the necessary pressure reduction between the condenser and evaporator.

These changes may require adjustments to valve sizing or calibration.

**Condenser Requirements**

The condenser heat-rejection requirement increases by approximately 2.27%, increasing the thermal load on the condenser.

**Overall System Performance**

The coefficient of performance decreases by approximately 9.49%, indicating greater compressor work input for the same cooling capacity.

---

## Engineering Conclusions

This project demonstrated how refrigerant selection affects the performance and mechanical requirements of a vapor-compression refrigeration system.

Although the R-1234yf system maintained the required 6.50 kW cooling capacity and identical saturation temperatures, the conversion produced:

- **33.65%** greater refrigerant mass flow.
- **14.47%** greater inlet volumetric flow and required compressor displacement.
- **10.53%** greater compressor power input.
- **9.49%** lower cooling coefficient of performance.
- **2.27%** greater condenser heat rejection.

These results indicate that refrigerant conversion requires consideration of compressor sizing, expansion-valve flow characteristics, condenser heat rejection, and overall energy consumption.

The project reinforced the importance of thermodynamic property evaluation and component-level energy balances when redesigning thermal systems.

## Technical Skills Applied

- First and second laws of thermodynamics
- Steady-flow energy balances
- Vapor-compression refrigeration-cycle analysis
- Saturated and superheated refrigerant property tables
- Liquid-vapor quality calculations
- Isentropic compressor efficiency
- Refrigeration coefficient of performance
- Compressor sizing and displacement analysis
- Comparative thermodynamic performance evaluation
