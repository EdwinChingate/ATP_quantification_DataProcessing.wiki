Extracts specific rows from a DataFrame based on predefined row identifiers typical of a microplate format.

This function checks for the presence of rows identified by the letters 'A' to 'H' in the DataFrame's index,
and returns a new DataFrame containing only those rows.

Parameters:
DFATP (DataFrame): The input DataFrame containing the ATP quantification data.

Returns:
DataFrame: A subset of the input DataFrame containing only the rows identified by 'A' to 'H' that are present in the index.

