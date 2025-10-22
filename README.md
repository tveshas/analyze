# Project Title

## Description
This project provides a Python script for processing data stored in Excel format, converting it to CSV, and leveraging GitHub Actions for Continuous Integration, including code linting and output publication.

## Setup
1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```
2. **Install Requirements**:
   Ensure you have Python 3.11+ and install the required libraries:
   ```bash
   pip install pandas==2.3
   ```

## Usage
1. **Execute the Python Script**:
   ```bash
   python execute.py
   ```
   This will process the data and generate the result in `result.json`, which will only be created in GitHub CI.

2. **CSV Conversion**:
   The Excel file `data.xlsx` is converted to `data.csv` automatically when running the script.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.