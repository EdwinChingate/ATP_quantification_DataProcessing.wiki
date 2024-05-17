Calculates the difference in days between a given time and a reference time.

This function converts the time components (year, month, day, hour, minute) into
a fractional day format and computes the difference in days between the target
time (TimeV) and a reference time (Ref).

- Parameters:
	- TimeV (list): A list containing the time components [year, month, day, hour, minute] of the target time.
	- Ref (list, optional): A list containing the reference time components [year, month, day, hour, minute]. Defaults to [2021, 1, 0, 0, 0].

- Returns:
float: The difference in days between the target time and the reference time.
