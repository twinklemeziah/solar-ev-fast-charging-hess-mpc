# Interview Preparation — Solar EV Fast Charging Station

## Elevator Pitch

> "My final-year project is the design of a solar-powered EV fast charging station with hybrid battery–supercapacitor energy storage and Model Predictive Control. The main objective is to reduce grid dependency while managing fluctuating solar generation and high EV charging demand. We use a 600 V DC bus, with the battery supporting sustained energy demand and the supercapacitor handling transient power requirements. The energy management controller coordinates the storage systems and allocates power among four EV charging loads based on priority. We also incorporate an inverter to support an AC home load. The system is being developed and evaluated in MATLAB/Simulink."

## Key Questions to Prepare

1. Why use solar energy for EV fast charging?
2. Why was a 600 V DC bus chosen over 48 V?
3. What is the difference between a battery and a supercapacitor?
4. Why is HESS better than a battery-only system?
5. How does a bidirectional DC-DC converter work?
6. What is MPPT and which algorithm did you implement?
7. What is the role of the DC-link capacitor?
8. How does MPC differ from conventional PI control?
9. What is the role of the cost function and weights in MPC?
10. How do you manage battery and supercapacitor SOC limits?
11. How do you allocate power among the four EV loads?
12. What happens when PV generation suddenly drops (cloud transient)?
