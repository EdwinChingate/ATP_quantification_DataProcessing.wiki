
Initializes and fills a summary table from an Excel file containing ATP quantification data.

This function reads an Excel file, identifies sheets with ATP data, processes them, and initializes a summary table for the data.

- Parameters:
FileName (str): The name of the Excel file containing the ATP quantification data.
SumTab (optional): An optional parameter to store the summary table. Defaults to 0.

- Returns:
list: A list containing:
- Sheet (list): Sheet names containing ATP data.
- SumTab (DataFrame): Initialized summary table.
- Samples (int): The number of samples.

