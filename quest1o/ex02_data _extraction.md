# Exercise 2: Data Extraction Template

## Choose an unstructured text (e.g., "John Doe, age 29, lives in Paris and works as a software engineer.").

salma , age 27 , lives in otukpo an works as IT support

### Create a template prompt:

"Extract the following fields from the text: Name, Age, Location, Occupation. Return the output in JSON format."

# Model Output:

{ "Name": "salma", "Age": 27, "Location": "Otukpo", "Occupation": "IT support" }

# Validate the output and ensure consistency across multiple inputs.

    Ibrahim , age 22 , lives in Red Light District , works as a Nurse

{ "Name": "Ibrahim", "Age": 22, "Location": "Red Light District", "Occupation": "Nurse" }

peace, age 27 , lives in John Patrick Street and works as Surveyor

{ "Name": "peace", "Age": 27, "Location": "John Patrick Street", "Occupation": "Surveyor" }

    Maryam, age 16 , lives in Bauchi an works as Medical Doctor

{ "Name": "Maryam", "Age": 16, "Location": "Bauchi", "Occupation": "Medical Doctor" }

The model was able to correctly extract the data from the prompt consistently even across multiple prompts.
