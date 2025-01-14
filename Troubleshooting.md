# Season Setup
# Swerve Drivetrain
## Jittery & Steer Motors Are Loud

You will need to fine tune your PID controls to improve how smooth your swerve drive is.
Quick Fix: If you are using the Phoenix Tuner Swerve Builder tool your issue might be that the code is trying to correct the steering too much. This can result in your swerve driving being loud and jittery.
1. open the generated swerve drive code in visual studio
2. locate and open the TunerConstants.java file under the folder `src/main/java/frc/robot/generated`
3. locate `Slot0Configs steerGains` around line 26
4. under steer gains, change the PID values in the parenthesis
5. KD, KS, KV, and KA should all be set to 0.0


# Motor Control