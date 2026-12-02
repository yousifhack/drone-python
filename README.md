# Vehicle Monitor

I wrote this Python script to practice working with battery and altitude readings. It runs through simulated readings, checks whether each one is valid, and prints a suggested action.

For example, a reading of 25% battery at 8 meters prints `return requested`. A reading of 150% battery at the same altitude gets flagged as invalid, and the script skips the action decision for that reading.

Run it with `python3 vehicle_monitor.py`. You can change the examples in `simulated_readings` to try other cases.
