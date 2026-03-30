# Data Entry Automation

## 📌 Overview

Automation tools and scripts designed to reduce manual data entry tasks, validate records, and streamline repetitive operations. This project includes batch processing scripts, data validation tools, logging systems, and practical examples for automating common back-office tasks.

### Problem Solved
- Manual data entry is time-consuming (reduces productivity)
- Human errors in data input (spelling, duplicates, formats)
- Need for batch processing large datasets
- Lack of audit trail and logging for compliance

---

## 🛠️ Tools & Technologies Used

- **Python**: Core automation scripts
- **Excel/CSV**: Data input/output formats
- **Logging**: Built-in Python logging module
- **Validation**: Data format checking
- **Platform**: Windows / Linux

---

## 📂 Project Structure

```
data-entry-automation/
├── README.md
├── requirements.txt
├── scripts/
│   ├── batch-data-processor.py
│   ├── data-validator.py
│   ├── csv-to-excel.py
│   ├── remove-duplicates.py
│   └── auto-log-generator.py
├── data/
│   ├── sample-input.csv
│   ├── sample-output.csv
│   └── error-log.txt
├── configs/
│   ├── validation-rules.json
│   └── mapping-template.json
├── docs/
│   ├── Setup-Guide.md
│   ├── Script-Documentation.md
│   └── Use-Cases.md
└── output/
    ├── processed-data/
    └── error-reports/
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.7+ installed
- pip package manager
- Basic command line experience
- CSV or Excel files with data

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/shrutiraut/data-entry-automation.git
   cd data-entry-automation
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify installation**
   ```bash
   python --version
   python -m pip list
   ```

4. **Place your data**
   ```bash
   # Copy your CSV/Excel to data/ folder
   cp your-file.csv data/sample-input.csv
   ```

---

## 📖 How to Use

### Script 1: Batch Data Processor

**Purpose**: Process multiple records from CSV file

**Usage**:
```bash
python scripts/batch-data-processor.py --input data/sample-input.csv --output data/processed-output.csv
```

**What it does**:
- Reads CSV file
- Cleans data (whitespace, formatting)
- Validates each record
- Outputs cleaned data
- Logs errors to error-log.txt

---

### Script 2: Data Validator

**Purpose**: Check data quality and compliance

**Usage**:
```bash
python scripts/data-validator.py --file data/sample-input.csv --rules configs/validation-rules.json
```

**Validation checks**:
- Email format validation
- Phone number format (10 digits)
- Date format (DD-MM-YYYY)
- No empty fields
- No duplicate records

---

### Script 3: CSV to Excel Converter

**Purpose**: Convert CSV to Excel format

**Usage**:
```bash
python scripts/csv-to-excel.py --input data/sample-input.csv --output data/output.xlsx
```

**Features**:
- Auto-adjusts column width
- Adds header row formatting
- Applies basic styling
- Preserves data types

---

### Script 4: Duplicate Remover

**Purpose**: Remove duplicate records from dataset

**Usage**:
```bash
python scripts/remove-duplicates.py --input data/sample-input.csv --output data/clean-output.csv
```

**Checks for duplicates**:
- Exact row duplicates
- Fuzzy matching (similar records)
- Email duplicates
- Phone number duplicates

---

### Script 5: Auto Log Generator

**Purpose**: Create audit trail and transaction logs

**Usage**:
```bash
python scripts/auto-log-generator.py --date 2026-03-30 --operation bulk-entry
```

**Generates logs with**:
- Timestamp
- Operation type
- Number of records processed
- Success/error count
- User information (if tracked)

---

## 📊 Expected Output

### Sample Input
```csv
Name,Email,Phone,Company,Date
John Doe,john@gmail.com,9876543210,ABC Corp,30-03-2026
Jane Smith,jane@email.com,9123456789,XYZ Ltd,29-03-2026
Invalid User,not-an-email,invalid,NO COMPANY,28-03-2026
```

### After Processing
```csv
Name,Email,Phone,Company,Date,Status
John Doe,john@gmail.com,9876543210,ABC Corp,30-03-2026,VALID
Jane Smith,jane@email.com,9123456789,XYZ Ltd,29-03-2026,VALID
Invalid User,not-an-email,invalid,NO COMPANY,28-03-2026,INVALID
```

### Error Log
```
[ERROR] Record 3: Invalid email format "not-an-email"
[ERROR] Record 3: Phone number incorrect length
[SUCCESS] 2 records processed successfully
[SUMMARY] 66.67% data quality | 1 errors found
```

---

## 💡 Real-World Use Cases

### Use Case 1: Daily Invoice Processing
- **Problem**: 500 invoices to enter daily
- **Solution**: Batch processor handles 500 records in 5 mins
- **Result**: Reduces manual entry time by 95%

### Use Case 2: Customer Database Cleanup
- **Problem**: 10,000 duplicate customer records
- **Solution**: Duplicate remover identifies & removes
- **Result**: Database reduced to 8,500 unique records

### Use Case 3: Data Format Conversion
- **Problem**: Data in CSV but system needs Excel
- **Solution**: CSV to Excel converter with formatting
- **Result**: Ready-to-upload file in 2 minutes

---

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| ModuleNotFoundError | Run `pip install -r requirements.txt` |
| File not found error | Check file path, use absolute path if needed |
| Encoding errors (special characters) | Try: `python script.py --encoding utf-8` |
| Memory error with large files | Split CSV into smaller chunks |
| Script runs but no output | Check logs in error-log.txt |

---

## 📚 Python Code Examples

### Basic CSV Reading
```python
import csv

with open('data.csv', 'r') as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row['Name'], row['Email'])
```

### Email Validation
```python
import re

def validate_email(email):
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email) is not None
```

### Logging Setup
```python
import logging

logging.basicConfig(filename='error-log.txt', level=logging.INFO)
logging.info("Data processing started")
```

---

## 📝 Best Practices

✅ Always backup original data before processing  
✅ Run validator before batch processing  
✅ Review error logs after each run  
✅ Use small test file first (10-20 records)  
✅ Document any custom validation rules  
✅ Schedule automated runs during off-hours  
✅ Maintain separate input/output folders  

---

## 🤝 Contributing & Support

Found a bug? Have ideas? Contact me:
- 📧 Email: [shrutiraut0706@gmail.com](mailto:shrutiraut0706@gmail.com)
- 🐙 GitHub: [@shrutiraut](https://github.com/shrutiraut)

---

## 📄 License

MIT License - Use freely for personal and commercial projects

---

*Created: March 2026 | Last Updated: March 30, 2026*
*Practical automation tools for back-office professionals*
