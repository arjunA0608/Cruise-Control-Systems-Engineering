# Cruise Control System — Simulink & Stateflow

A systems engineering project investigating closed-loop vehicle speed control, operating-mode logic, and system reliability through simulation and failure mode and effects analysis (FMEA).

**Author:** Arjun Ananthanarayanan

## Model overview

The Simulink model contains a PID controller, vehicle longitudinal dynamics, actuator limits, and a Stateflow chart for the Off, Standby, and Cruise modes. The chart processes driver inputs for setting and resuming speed, increasing the speed setpoint, and braking.

The project investigates how a cruise control system responds to hill disturbances and faults affecting feedback and actuation.

## Fault injection and FMEA

The FMEA evaluates six failure modes using severity, occurrence, and detection estimates. Risk priority number (RPN) is their product.

| Failure mode | Initial RPN | Status |
| --- | ---: | --- |
| Speed sensor +2 m/s offset | 216 | Injected; mitigation pending |
| Speed sensor stuck output | 189 | Planned |
| Brake input stuck low | 144 | Planned |
| Reduced actuator force (60%) | 90 | Planned |
| Vehicle mass variation | 72 | Planned |
| Brake input stuck high | 18 | Planned |

### Documented fault-injection result

For FM-01, a +2 m/s offset was introduced into the speed feedback at 70 seconds. According to the FMEA's approximate scope readings, actual speed changed from 24.6 m/s before the fault to 22.6 m/s after it. The approximately 2 m/s speed error demonstrates the impact of biased feedback on closed-loop control.

The FMEA proposes a rate-of-change monitor and a latched fault flag that would transition the controller to Standby and inhibit re-engagement. Implementation and post-mitigation verification are pending. RPN values are initial engineering estimates, not measured field reliability statistics.

## Repository contents

- [Simulink model](Simulink/CarUphill.slx)
- [FMEA and rating scales](Safety/CruiseControl_FMEA_rev_1.xlsx)

## Running the model

The model was saved in MATLAB R2026b Update 3. MATLAB, Simulink, and Stateflow are needed.

1. Download or clone the repository.
2. Open MATLAB and navigate to the repository root.
3. Open the model:

   ```matlab
   open_system(fullfile('Simulink','CarUphill.slx'))
   ```

4. Run the simulation and inspect the speed response on the Scope block.

## Next steps

- Document system requirements and link them to FMEA requirement references.
- Capture and export simulation results and define acceptance criteria.
- Implement and verify sensor fault detection and safe mode transition.
- Evaluate remaining failure modes and update the FMEA with measured results.

This is a simulation-based engineering portfolio project, not a validated production automotive controller.
