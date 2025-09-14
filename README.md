# LSTM-HAR
LSTM Human Activity Recognition

1. What is this data?
This dataset is for Human Activity Recognition (HAR) using smartphones.
It contains sensor data collected from 30 volunteers performing six activities:

Walking
Walking Upstairs
Walking Downstairs
Sitting
Standing
Laying
Each person wore a smartphone on their waist. The phone’s accelerometer and gyroscope recorded movement data.

2. How is the data collected?
The phone records 3-axis acceleration (x, y, z) and 3-axis angular velocity (x, y, z) at a rate of 50 times per second (50Hz).

3. What is a "window"?
Instead of using every single reading, the data is grouped into windows.
A window is a short segment of sensor data, specifically 2.56 seconds long.
Each window contains 128 readings (2.56 seconds × 50 readings/second = 128 readings).
Windows overlap by 50%, so each new window starts halfway through the previous one.

4. What is a "time step"?
A time step is a single moment in time within a window.
In this dataset, each window has 128 time steps.
At each time step, the phone records 9 sensor values (3 for body acceleration, 3 for gyroscope, 3 for total acceleration).'

Hence,
You have 7352 windows (samples).
Each window represents 2.56 seconds of sensor data.

Inside each window:
You have 128 rows (time steps), each row is a moment in time during those 2.56 seconds. At each time step, you record 9 sensor values (features).
So, for every window:

128 rows = 128 moments (readings) in 2.56 seconds
9 columns = 9 sensor features per moment
Summary:

7352 windows (samples)
Each window: 128 time steps (rows), 9 features (columns)