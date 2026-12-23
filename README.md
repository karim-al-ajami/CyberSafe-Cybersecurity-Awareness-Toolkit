# CyberSafe – Cybersecurity Awareness Toolkit

**Course:** Introduction to Cybersecurity  
**Project Type:** Python Console Application  
**Prepared by:** Karim Al Ajami  
**Programming Language:** Python 3

## Project Overview

CyberSafe is a beginner-friendly Python application designed to introduce users to basic cybersecurity concepts and online safety practices.

The application helps users understand common cybersecurity risks through simple interactive tools, including password strength checking, suspicious URL analysis, a cybersecurity awareness quiz, and practical security tips.

The main goal of this project is to promote cybersecurity awareness and encourage safer online behavior.

## Project Objectives

- Understand the importance of strong passwords.
- Learn how to recognize suspicious website URLs.
- Improve awareness of phishing attacks.
- Understand basic cybersecurity practices.
- Apply fundamental Python programming concepts.

## Main Features

### 1. Password Strength Checker

- Evaluates password length.
- Checks lowercase and uppercase letters.
- Checks numbers and special characters.
- Classifies passwords as Weak, Moderate, or Strong.
- Provides suggestions to improve password security.

### 2. Suspicious URL Checker

- Analyzes URLs using basic security indicators.
- Checks whether the URL uses HTTPS.
- Identifies IP addresses used as hostnames.
- Detects unusually long hostnames.
- Looks for suspicious words and URL patterns.
- Displays a warning level based on the detected indicators.

### 3. Cybersecurity Awareness Quiz

- Includes multiple-choice cybersecurity questions.
- Covers phishing, password security, MFA, email attachments, and software updates.
- Provides feedback after each answer.
- Displays the final quiz score.

### 4. Security Tips

Provides practical recommendations, such as:

- Use strong and unique passwords.
- Enable Multi-Factor Authentication (MFA).
- Avoid suspicious links and attachments.
- Keep software updated.
- Back up important files regularly.

## Technologies Used

- **Programming Language:** Python 3
- **Regular Expressions:** re
- **URL Parsing:** urllib.parse
- **Testing:** unittest
- **External Libraries:** None

## Project Structure

```text
CyberSafe/
│
├── cybersafe/
│   ├── __init__.py
│   ├── app.py
│   ├── password_checker.py
│   ├── url_checker.py
│   └── quiz.py
│
├── tests/
│   └── test_cybersafe.py
│
├── main.py
├── requirements.txt
├── PROJECT_REPORT.md
└── README.md
```

## Installation and Setup

Follow these steps to run the project:

1. Install Python 3.10 or later.
2. Download or clone the project repository.
3. Extract the project folder if downloaded as a ZIP file.
4. Open the project folder in Visual Studio Code or another Python editor.
5. Open the terminal inside the project folder.
6. Run the following command:

```bash
python main.py
```

On some systems, use:

```bash
python3 main.py
```

No additional packages are required because the project uses Python's standard library.

## Running Tests

The project includes basic unit tests for the password checker and URL analyzer.

Run the tests using:

```bash
python -m unittest discover -s tests -v
```

## Project Limitations

CyberSafe is an educational project and not a professional cybersecurity product.

- The password checker uses basic rules to evaluate password strength.
- The URL checker identifies selected warning indicators but cannot confirm whether a website is safe or malicious.
- The application does not scan websites or networks.
- User-entered passwords and URLs are not stored.
- The results should be treated as educational guidance, not a security guarantee.

## Future Improvements

Possible future enhancements include:

- Developing a graphical user interface (GUI).
- Adding more cybersecurity quiz questions.
- Saving quiz scores and progress.
- Improving password analysis.
- Integrating a trusted threat-intelligence service.

## Conclusion

CyberSafe provides a simple and interactive introduction to cybersecurity awareness using Python.

Through its different features, users can learn about password security, suspicious URLs, phishing awareness, and safe internet practices.

The project also demonstrates basic Python concepts such as functions, modules, conditional statements, loops, lists, and unit testing.

## Author

**Karim Al Ajami**

**Course:** Introduction to Cybersecurity

