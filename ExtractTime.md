
Extracts the date and time information from a DataFrame containing ATP quantification data.

This function searches through the DataFrame to find the 'End Time:' entry, extracts the corresponding date and time information, and returns it in a structured format.

- Parameters:
DFATP (DataFrame): The DataFrame containing the ATP quantification data.

- Returns:
list: A list containing:
- Year (int): The extracted year.
- Month (int): The extracted month.
- Day (int): The extracted day.
- Hour (int): The extracted hour in 24-hour format.
- Minute (int): The extracted minute.
- FullD (str): The full date string formatted with underscores and hyphens.

