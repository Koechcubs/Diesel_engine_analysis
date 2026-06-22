## Diesel Engine performance analysis
This analysis focuses on generic data of a diesel engine over a span of 200s. Analysis of brake power, torque, coolant temperature and brake specific fuel consumption is related. This data includes:
  - Time_sec
  - Engine_RPM
  - Engine_Load_pct
  - Brake_power_Nm
  - Coolant_temp_c
  - Exhaust_gas_temp_c
  - Fuel_Flow_kgh
  - Torque_Nm
  - Boost_pressure_bar

## Getting started
To get started , you need this programs installed in your machine; python with the following libraries
  - numpy
  - pandas
  - matplotlib

## Analysis done
- Relationship between fuel flow and engine speed
- Coolant temperature against time over different engine speed
- Relationship between calculated power and measured power
- Relationship between torque and power ove different engine speed
- Region where the engine operates most efficiently

## key insights
- Engine speed(RPM) is a function of the fuel flow. Increase in fuel flow increase the engine rpm
- Coolant temperature increases with engine speed over time. More heat is generated with time and this is taken away by the coolant
- Brake power developed by and engine relates with the torque based on the equation P = Tw. The measured power confirms this relationship
- Torque and Engine power increases with engine speed
- Efficient operating range of an engine is around 1600 rpm to 2500 rpm