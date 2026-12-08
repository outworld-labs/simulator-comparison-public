# Simulator comparison

Horizon Engine, MuJoCo 4.0.1, and Genesis World 1.4.5 run the same 24 rigid-body test conditions. Each trajectory lasts 10 seconds with a 1 ms timestep. The table shows mean error against analytical references across the conditions for each test.

| Mean error | Horizon Engine | MuJoCo | Genesis |
|---|---:|---:|---:|
| Static friction drift (mm) | 3.664e-10 | 16.67 | 8.352 |
| Stopping distance (%) | 0.0006712 | 0.6224 | 0.7375 |
| Sliding endpoint across headings (%) | 0.0005698 | 23.5 | 23.71 |
| Stack height (mm) | 0.01215 | 1.945 | 173.4 |
| Resting contact height (mm) | 1.388e-14 | 0.01707 | 0.00428 |
| Pendulum period (%) | 0.0001007 | 4.606e-05 | 4.718e-05 |
| Pendulum peak energy deviation (%) | 3.263e-05 | 0.2099 | 0.2106 |

## Test conditions

- **Static friction:** Measure downhill drift on 10°, 20°, and 25° inclines. The block should remain at rest.
- **Sliding:** Compare stopping distance with v²/(2μg) at 0.25, 0.5, and 1 m/s. At 0.5 m/s, also measure endpoint error at seven headings from 0° to 90°.
- **Stacks and resting contact:** Measure height error over the final second for stacks of 1, 5, 10, and 20 cubes and for a single cube at four masses from 0.01 to 10 kg.
- **Pendulum:** Release a rigid pendulum from 10°, 45°, and 90°. Compare the measured period with the finite-amplitude analytical period and measure the peak deviation from initial mechanical energy.

Gravity is 9.81 m/s² and the friction coefficient is 0.5. MuJoCo uses its default solver and contact settings. Genesis uses its default CPU solver in float32 with MJCF import armature set to zero to match the specified bodies. Horizon Engine and MuJoCo use float64.

## Data

[Comparison by condition](comparison.csv) lists the error for each simulator side by side. The [data folder](data) contains the recorded trajectories. For example, [stack-5](data/stack-5) contains three compressed CSVs for the five-cube test, one per simulator.

Each CSV has a header and 10,001 samples. Time is in seconds, positions and heights in meters, linear velocity in m/s, and angular velocity in rad/s. In the stack test, position and velocity refer to the first cube. Stack height covers the whole stack.
