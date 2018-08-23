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

## templates/result.html
- name displayed with `<h1>` tag
- subheadings displayed with `<h2>` tag
  - content displayed using loops made available with Python flask

## static/main.js
- global variables:
  - `qLabels`: a list of labels for all the questions
  - `qIDs`: a list of names/ids for all the questions
    - personal questions
      - `personal_firstname`
      - `personal_lastname`
      - `personal_email`
      - `personal_address1`
      - `personal_address2`
      - `personal_city`
      - `personal_state`
      - `personal_zip` 
      - `personal_country`
    - education questions
      - `edu_name`
      - `edu_level`
      - `edu_city`
      - `edu_state`
      - `edu_grad_date`
    - experience questions
      - `job_title`
      - `job_company`
      - `job_location`
      - `job_start_date`
      - `job_end_date`
      - `job_description`
    - leadership questions
      - `leadership_activity`
      - `leadership_title`
      - `leadership_location`
      - `leadership_start_date`
      - `leadership_end_date`
      - `leadership_description`
- standard parameters:
  - `section`: a string representing the div id the content will go into
  - `qLabel`: a string representing the label text for each question
  - `qID`: a string representing the name and id of the question
  - `required`: a boolean representing whether or not the question is required
- `addTextQuestion(standard)` a function that adds a text field question
- `addEmailQuestion(standard)` a function that adds an email field question
- `addPhoneQuestion(standard)` a function that adds a phone number field question
- `addListQuestion(standard, options)` a function that adds a list field question, using a list of `options`
- `addDateQuestion(standard)` a function that adds a date field question
- `addLongQuestion(standard)` a function that adds a long text box 
- `fillForm()` to fill the form with test data (used to test code)
- `fill(id, val)` to change the value of an input field via `id` using `val`.