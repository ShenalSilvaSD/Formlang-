# FORMLANG-WITH-LEX-YACC
📝 FORMLANG-WITH-LEX-YACC
A specialized DSL (Domain Specific Language) designed to streamline the creation of HTML forms. Built using Lex (Lexical Analyzer) and Yacc (Parser Generator), this tool converts high-level form definitions into clean, functional HTML code. 

🚀 Features

⚡ Rapid Prototyping: Generate complex HTML forms using simple, readable syntax. 



🛠 Multi-Type Support: Handles text, email, number, password, date, file, textarea, checkbox, radio, and dropdown. 



🧩 Attribute Management: Easily define attributes like required, min, max, pattern, and placeholder. 



✅ Validation Logic: Includes syntax for defining form validation rules and error messages. 



✨ Auto-Formatting: Features an internal capitalize helper to automatically format labels from field names. 


📂 Project Structure

parser.y: The Yacc grammar file defining the language structure and HTML generation logic. 


example.form: A sample input file demonstrating the language capabilities. 

README.md: Project documentation.

🛠 Installation & Usage
To compile and run the generator, you will need flex, bison, and gcc installed on your system.

Generate the Parser:

Bash

bison -d parser.y
flex lexer.l
gcc lex.yy.c parser.tab.c -o formlang
Run the Generator:

Bash

./formlang < example.form
View Results: The tool generates an output.html file containing your structured form. 

📝 Syntax Example
Define your form structure in a .form file like this:

C++

form Registration {
  section Personal {
    field fullName: text required; [cite: 45]
    field age: number min=18 max=65; [cite: 46]
    field gender: radio options=["Male", "Female"]; [cite: 47]
    field country: dropdown options=["USA", "UK", "Other"]; [cite: 48]
  }

  validate {
    if age < 18 {
      error "You must be at least 18."; [cite: 49, 50]
    }
  }
}
