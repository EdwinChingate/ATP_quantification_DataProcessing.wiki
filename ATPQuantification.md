Quantifies ATP concentration for samples based on calibration curves.

This function reads calibration data and sample data from files, calculates ATP concentration using the calibration curves, and optionally saves the results to a file.

### Parameters
- CalCurFile (str or DataFrame, optional): The path to the Excel file containing calibration data or a DataFrame with the calibration data. Defaults to an empty string.
name (str, optional): The name of the Excel file containing calibration data. Defaults to an empty string.
- Folder (str, optional): The folder containing the sample data files. Defaults to the current working directory.
- Save (int, optional): A flag indicating whether to save the results to a file (1) or not (0). Defaults to 0.

### Returns
- DataFrame: A DataFrame containing the quantified ATP concentrations.
