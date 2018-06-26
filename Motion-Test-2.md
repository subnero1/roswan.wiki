## Summary for motion test 1
### Things that went well
- Completed 2/3 goals
- Obtain two decent bag files for the phase 3 (localization & high-level control)

### Things that went mad
- Messed up the code after land trial and wasted about an hour trying to find the bug.
- laptop battery ran out too fast.
- Laptop screen too dim to do any code changes.

### Things to improve in the future
- Don't change the code after the field test.
- Bring the 'shade' for the field test.

## Motion test 2
### Goals
- tuning for yaw controller
- a bag recording of compass, gps and cmd_vel msgs
- loiter
- 3 point mission with recording

### Things to be done
- Software
  - rewrite compass driver
  - Integrate and preliminary move_base test
  - motion_test1_sim to estimate speed and turn command from gps and imu data
  - action manager for loiter
  - action manager for 3 point mission

- Hardware