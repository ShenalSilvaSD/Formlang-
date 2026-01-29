# 📝 FORMLANG-WITH-LEX-YACC
### 🚀 DHL and HTML Form Generator

[cite_start]A Domain Specific Language (DSL) and compiler toolset built with **Lex** and **Yacc** to automate the generation of structured HTML forms[cite: 1]. [cite_start]This tool simplifies web development by converting high-level form definitions into functional HTML code[cite: 44].

---

## 🌟 Key Features

* [cite_start]**⚡ Rapid Generation**: Define full forms using a clean, brace-delimited syntax[cite: 9, 10].
* [cite_start]**🛠️ Component Variety**: Supports `text`, `email`, `number`, `password`, `date`, `file`, `textarea`, `checkbox`, `radio`, and `dropdown`[cite: 15, 16, 17, 18, 21].
* [cite_start]**🔡 Smart Labeling**: Automatically generates user-friendly labels from field names using a built-in capitalization helper[cite: 3, 4, 14].
* [cite_start]**⚙️ Attribute Support**: Handles standard HTML attributes like `required`, `pattern`, `min`, `max`, `rows`, and `cols`[cite: 27, 29, 30, 46].
* [cite_start]**🛡️ Validation Logic**: Includes syntax for defining `if` conditions and custom error messages[cite: 38, 40].

---

## 📂 Project Architecture

The system follows a standard compiler pipeline:
* [cite_start]**Lexical Analysis**: (Defined in `lexer.l`) Tokenizes keywords like `FORM`, `FIELD`, and `META`[cite: 6].
* [cite_start]**Syntax Parsing**: (`parser.y`) Enforces the grammar for sections, fields, and validation blocks[cite: 11, 13, 37].
* [cite_start]**Code Generation**: The parser directly outputs HTML elements to `output.html` during the reduction of grammar rules[cite: 42, 44].

---

## 🛠️ Installation & Usage

### 1. Prerequisites
Ensure you have the following installed:
* **Flex** (Lexical Analyzer)
* **Bison** (Parser Generator)
* **GCC** (C Compiler)

### 2. Compilation
Run the following commands in your terminal:
```bash
# Generate the parser files
bison -d parser.y

# Generate the lexer
flex lexer.l

# Compile the final executable
gcc lex.yy.c parser.tab.c -o formlang
