OIBSIP_PasswordGenerator_03

Description:
A Python-based advanced password generator with a graphical user interface that allows users to generate strong and secure passwords based on selected criteria such as uppercase letters, lowercase letters, numbers, symbols, and excluded characters.

--------------------------------------------------------------
TABLE OF CONTENTS

- Installation
- How to Use
- Features
- Description of Options
- Tech Used
- Contributions
- Methodology

--------------------------------------------------------------
INSTALLATION

1. Download this repository as a ZIP file or clone it.
2. Extract the folder.
3. Open the folder and locate password_generator.py
4. Run the script using Python:

   python password_generator.py

Required libraries:

   pip install tkinter

Note: Tkinter comes pre-installed with most Python distributions.

--------------------------------------------------------------
HOW TO USE

1. Run the script: python password_generator.py
2. Enter the desired password length (minimum 8).
3. Select the character types to include:
   - Uppercase letters
   - Lowercase letters
   - Numbers
   - Symbols
4. (Optional) Enter characters to exclude.
5. Click "Generate Password".
6. Click "Copy to Clipboard" to copy the generated password.

--------------------------------------------------------------
FEATURES

- Minimum password length validation
- Option to include uppercase, lowercase, numbers, and symbols
- Exclude specific characters from password
- Randomized and secure password generation
- Copy password directly to clipboard
- Simple and user-friendly GUI

--------------------------------------------------------------
DESCRIPTION OF OPTIONS

Field / Button                  | Function
--------------------------------|------------------------------------------
Password Length                 | Sets length of the password (min 8)
Include Uppercase               | Adds A–Z characters
Include Lowercase               | Adds a–z characters
Include Numbers                 | Adds 0–9 digits
Include Symbols                 | Adds special characters
Exclude Characters              | Removes specific characters from password
Generate Password               | Generates a secure password
Copy to Clipboard               | Copies password to clipboard

--------------------------------------------------------------
TECH USED

- Language: Python
- Libraries: Tkinter, Random, String

--------------------------------------------------------------
CONTRIBUTIONS

- Follow the CONTRIBUTING.md guidelines.
- Pull requests are welcome.

--------------------------------------------------------------
METHODOLOGY

Password Generator Workflow:

1. User enters desired password length.
2. User selects character types to include.
3. Optional exclusion of specific characters.
4. At least one character from each selected type is ensured.
5. Remaining characters are randomly selected.
6. Password characters are shuffled for randomness.
7. Final password is displayed and can be copied to clipboard.

--------------------------------------------------------------
Author: @Ruchitha

THANK YOU!
