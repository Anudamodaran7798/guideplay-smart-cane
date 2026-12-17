# GuidePlay Smart Cane

Our team used vibration to provide feedback on cane movements during practice.

**Original Propeller firmware** · C · Parallax SimpleIDE

[Project gallery](https://anu-kumarakurup-robotics.mortyyy.chatgpt.site/#project-cane) · [Project brief (PDF)](https://anu-kumarakurup-robotics.mortyyy.chatgpt.site/files/guideplay-smart-cane.pdf)

<img src="preview.jpg" width="640" alt="Sensor and controller">

NYU Tandon · Team 5 · Spring 2026 · Anudamodaran Kumarakurup and teammates

GuidePlay uses motion measurements, ultrasonic ranging and vibration cues to turn cane practice into four exercises. The team named the embedded software project Pathfinder. The files here preserve that original name and source.

## Explore the firmware

Open `Pathfinder/Pathfinder.side` in Parallax SimpleIDE. The project targets a Propeller Activity Board and uses the SimpleTools and SimpleI2C libraries supplied separately with the development environment.

| File | What to look for |
| --- | --- |
| Pathfinder.c | Twist gestures select an exercise and difficulty. Holding still confirms a choice. |
| modes.c | Sweeping, touch rhythm, shorelining and ground practice each have a separate scoring loop. |
| config.h | Pin assignments, thresholds and session settings |
| imu.c | MPU6050 startup and calibration over 50 samples |
| ultrasonic.c | Trigger and echo measurements for three range sensors |
| motors.c | Left, right and front vibration cues and score feedback |

## Reading the results

In sweeping mode, the firmware follows the peak gyroscope reading between direction reversals. Each qualifying reversal earns a point. Other modes can score once per loop, so the totals differ in meaning. The nominal session is 300 iterations with a 100 ms pause each. Sensor reads and motor pulses can extend the elapsed time.

## Prototype limitations

This classroom prototype is for supervised bench evaluation only. Do not rely on it for navigation or obstacle avoidance. Check the actual board wiring before use. The I²C definitions in `config.h` select pins 9 and 10 even though the adjacent comment describes the board's default bus. The source is unchanged. This copy has not been tested on a physical board.

The final feedback thresholds are shared across exercises. Sweeping awards at most one point per accepted reversal. At 800 ms per half-sweep, a nominal 30-second exercise yields about 37 opportunities, well below the 150 and 210 point thresholds in `result_buzz`. For this mode the individual feedback cues are more informative than the final pulse count.
