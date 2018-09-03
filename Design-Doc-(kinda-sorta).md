# This is a Python Flask web app that takes user input from an HTML form and uses Python to parse it to create a formatted resume in HTML. 

## hello.py
- `survey()` function to display the survey page
- `result()` function to display the result page
- `parse(responses)` function to parse the response, given as a dictionary. returns a list of objects (lists/dictionaries) that represents different sections of the user input.

## templates/form.html:
- div for personal info, with only one input module
- div for education info, with one input module displayed
  - a button underneath to append more modules
- div for experience info, with one input module displayed
  - a button underneath to append more modules
- div for leadership info, with one input module displayed
  - a button underneath to append more modules
- a button to submit the form

## templates/result.html
- name displayed with `<h1>` tag
- subheadings displayed with `<h2>` tag
  - content displayed using loops made available with Python flask

## static/main.js
- global variables:
  - `personal`: an object containing the name of the div it belongs to, a list `id_tags` of the ids the questions will have, a list `labels` of the labels for the questions, a list `qTypes` of the type of questions it will have, a list `list_info` for any list information, and an int `count` to count how many times a module has been used.
  - `education`: an object containing the name of the div it belongs to, a list `id_tags` of the ids the questions will have, a list `labels` of the labels for the questions, a list `qTypes` of the type of questions it will have, a list `list_info` for any list information, and an int `count` to count how many times a module has been used.
  - `experience`: an object containing the name of the div it belongs to, a list `id_tags` of the ids the questions will have, a list `labels` of the labels for the questions, a list `qTypes` of the type of questions it will have, and an int `count` to count how many times a module has been used.
  - `personal`: an object containing the name of the div it belongs to, a list `id_tags` of the ids the questions will have, a list `labels` of the labels for the questions, a list `qTypes` of the type of questions it will have, and an int `count` to count how many times a module has been used.

- `createTitle(section, qLabel)` given a div id `section` and the label `qLabel` of the question, create a title for the question.
- `makeBreak(section)` given a div id `section`, create two line breaks.
- `addQuestion(section, qLabel, qID, qiType)` given a div id `section`, a question label `qLabel`, the id of the question `qID`, and the type of question `qiType`, create the question with appropriate input type and attributes.
- `getAttributes(qType)` given a question type `qType`, return a dictionary with the proper attribute names and values.
- `addListQuestion(section, qLabel, qID, options)` given the standard parameters and a list of the `options`, create a dropdown menu question.
- `addSection(section)` given the section object, add the proper questions

- `fillForm()` to fill the form with test data (used to test code)
- `fill(id, val)` to change the value of an input field via `id` using `val`.