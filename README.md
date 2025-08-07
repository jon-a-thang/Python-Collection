# Python-Collection

A comprehensive collection of Python scripts and utilities for various automation tasks, data processing, email handling, and file management operations.

**Author:** Jonathan Jang  
**License:** MIT License

---

## 📁 Repository Structure

This repository contains 8 main directories, each focusing on specific functionality:

```
Python-Collection/
├── Box_Api/                    # Box.com file upload automation
├── Email_2FA/                  # Two-factor authentication code extraction
├── Error_Catching_Via_Email/   # Error notification system
├── Excel_Zipcode/              # Excel data extraction and manipulation
├── Hash/                       # File hashing utilities
├── PDF_Processor/              # Advanced PDF data mining
├── Selenium/                   # Web automation scripts
└── Sending_Emails/             # Email sending utilities
```

---

## 📂 Detailed Directory Documentation

### 🗂️ Box_Api/
**Purpose:** Automated file and folder upload to Box.com using their API and Selenium web automation.

#### Files:
- **`Box_Upload.py`** (4.9KB, 134 lines)
  - **Functionality:** Automates the entire Box.com upload process
  - **Features:**
    - Automatic login to Box developer console
    - Developer token generation and management
    - Folder creation with timestamp
    - Batch upload of files and subfolders
    - Shared link generation
    - Automatic token revocation for security
  - **Dependencies:** `selenium`, `boxsdk`, `time`, `datetime`
  - **Requirements:** Box.com account, Chrome WebDriver, Box API credentials

- **`README.md`** - Setup instructions and requirements

---

### 🔐 Email_2FA/
**Purpose:** Extract two-factor authentication codes from email messages automatically.

#### Files:
- **`2FA.py`** (3.5KB, 113 lines)
  - **Functionality:** Connects to Gmail via IMAP and extracts 2FA codes
  - **Key Functions:**
    - `get_inbox()`: Searches inbox for specific sender and subject
    - `get_mfa_code()`: Extracts 6-digit authentication codes using regex
  - **Features:**
    - Handles both plain text and HTML email formats
    - Supports multiple authentication code formats
    - Filters emails by sender and subject line
  - **Dependencies:** `imaplib`, `email`, `re`, `html2text`
  - **Requirements:** Gmail account with IMAP enabled

- **`README.md`** - Usage instructions and requirements

---

### 📧 Error_Catching_Via_Email/
**Purpose:** Template system for sending error notifications via email in automated scripts.

#### Files:
- **`error_catching_via_email.py`** (2.3KB, 79 lines)
  - **Functionality:** Error handling and notification system
  - **Key Functions:**
    - `send_error_email()`: Sends formatted error notifications
    - `main()`: Demonstrates error catching with try/except
  - **Features:**
    - HTML email formatting
    - Multiple recipient support
    - Automatic script name detection
    - Error message inclusion
  - **Dependencies:** `smtplib`, `email.mime.text`, `os`, `re`
  - **Use Case:** Integration into automation scripts for error monitoring

- **`README.md`** - Template usage guide

---

### 📊 Excel_Zipcode/
**Purpose:** Excel file manipulation for data extraction and column creation, specifically for address/zipcode processing.

#### Files:
- **`excel_zipcode.py`** (1.1KB, 49 lines)
  - **Functionality:** Specific implementation for zipcode extraction
  - **Process:**
    - Reads Excel file and extracts ADDRESS column
    - Parses addresses to extract zipcodes
    - Creates new zipcode column
    - Exports enhanced Excel file
  - **Dependencies:** `pandas`

- **`excel_zipcode_universal.py`** (1.3KB, 55 lines)
  - **Functionality:** Generalized version with configurable parameters
  - **Features:**
    - Configurable file paths
    - Flexible column names
    - Template for various data extraction needs
  - **Dependencies:** `pandas`

- **`README.md`** - Usage differences between versions

---

### 🔐 Hash/
**Purpose:** File integrity verification through cryptographic hashing.

#### Files:
- **`hash_file.py`** (774B, 36 lines)
  - **Functionality:** Generates cryptographic hashes for files
  - **Key Function:** `hash_file()` - Processes files in chunks to handle large files
  - **Features:**
    - Multiple hash algorithms (SHA-256, SHA-1, MD5, SHA3-256)
    - Memory-efficient chunk processing
    - Configurable algorithm selection
  - **Dependencies:** `hashlib`
  - **Use Cases:** File integrity checking, duplicate detection, security verification

- **`ReadME.md`** - Algorithm selection guide

---

### 📄 PDF_Processor/
**Purpose:** Advanced PDF document processing and data extraction system with OCR capabilities.

#### Files:
- **`pdf_processor.py`** (49KB, 1095 lines)
  - **Functionality:** Comprehensive PDF data mining and processing
  - **Key Features:**
    - Multi-method PDF text extraction (HTML conversion, direct text, OCR)
    - Insurance document processing (carriers, policy numbers, dates)
    - Document classification and categorization
    - File organization and renaming
    - Batch processing capabilities
  - **Key Functions:**
    - `get_filenames()`: PDF file discovery
    - `pdf_to_html()`: PDF to HTML conversion
    - `get_policy_num()`: Policy number extraction
    - `policy_num_digit_check()`: Policy number validation
  - **Dependencies:** `pdfminer`, `BeautifulSoup`, `PyPDF2`, `pdf2image`, `pytesseract`, `selenium`, `enchant`
  - **Use Cases:** Insurance document processing, automated data extraction

- **`pdf2txt.py`** (8.2KB, 205 lines)
  - **Functionality:** Command-line PDF to text conversion utility
  - **Features:**
    - Multiple output formats (text, HTML, XML, tag)
    - Layout analysis parameters
    - Page range selection
    - Password-protected PDF support
  - **Dependencies:** `pdfminer.six`
  - **Note:** Based on pdfminer library functionality

- **`README.md`** - Processing methods and library credits

---

### 🌐 Selenium/
**Purpose:** Web automation and browser-based task automation.

#### Files:
- **`README.md`** - Collection overview (currently minimal content)
- **Note:** Directory appears to be prepared for Selenium-based automation scripts

---

### 📬 Sending_Emails/
**Purpose:** Email sending utilities for different types of email communications.

#### Files:
- **`send_text_email.py`** (1.3KB, 52 lines)
  - **Functionality:** Simple text-based email sending
  - **Key Function:** `send_text_email()` - Sends HTML-formatted text emails
  - **Features:**
    - Text formatting (newlines to HTML breaks)
    - Gmail SMTP integration
    - HTML email support
  - **Dependencies:** `smtplib`, `email.mime.text`, `re`

- **`send_attachment_email.py`** (2.4KB, 79 lines)
  - **Functionality:** Email sending with file attachments
  - **Key Function:** `send_attachment_email()` - Creates zip archives and sends via email
  - **Features:**
    - Automatic zip file creation
    - Multiple recipient support
    - Attachment size error handling
    - Base64 encoding for attachments
  - **Dependencies:** `smtplib`, `email`, `shutil`

- **`README.md`** - Feature comparison between scripts

---

## 🛠️ Common Dependencies

The scripts in this collection utilize various Python libraries:

### Core Libraries:
- **Standard Library:** `os`, `re`, `csv`, `datetime`, `shutil`, `smtplib`, `email`
- **Data Processing:** `pandas` (Excel manipulation)
- **Email Handling:** `imaplib` (IMAP), `smtplib` (SMTP)
- **Web Automation:** `selenium` (browser automation)
- **PDF Processing:** `pdfminer`, `PyPDF2`, `pdf2image`, `pytesseract`
- **Text Processing:** `BeautifulSoup`, `html2text`, `enchant`
- **Security:** `hashlib` (cryptographic hashing)
- **External APIs:** `boxsdk` (Box.com API)

### Installation:
```bash
pip install pandas selenium beautifulsoup4 html2text pyenchant PyPDF2 pdf2image pytesseract pdfminer.six boxsdk
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/username/Python-Collection.git
   cd Python-Collection
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt  # If available
   # Or install individual packages as needed
   ```

3. **Configure credentials:**
   - Update email credentials in email-related scripts
   - Set up Box.com API credentials for Box_Api
   - Configure file paths in processing scripts

4. **Run individual scripts:**
   ```bash
   python Excel_Zipcode/excel_zipcode_universal.py
   python Hash/hash_file.py
   # etc.
   ```

---

## 📋 Use Cases

- **Document Processing:** Automated PDF data extraction for insurance documents
- **Email Automation:** Sending notifications, reports, and alerts
- **Data Processing:** Excel file manipulation and data extraction
- **Security:** File integrity verification through hashing
- **Cloud Storage:** Automated file uploads to Box.com
- **Authentication:** 2FA code extraction for automated workflows
- **Error Monitoring:** Automated error notification systems

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2022 Jonathan Jang

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements or additional utilities.

---

## ⚠️ Security Notes

- **Credentials:** Never commit actual passwords or API keys to version control
- **Email Security:** Use app-specific passwords for Gmail integration
- **File Permissions:** Ensure proper file permissions for sensitive operations
- **Error Handling:** Implement proper error handling in production environments

