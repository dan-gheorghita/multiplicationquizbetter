# MultiplicationQuizBetter.py

**Math Quiz Program Description**

This Python program implements a simple math quiz that tests users' multiplication skills. The quiz consists of 10 questions, and the user has a limited amount of time (8 seconds) and attempts (3) to answer each question.

**Program Flow**

1. The program initializes variables:
	* `numberOfQuestions`: the total number of questions in the quiz (10).
	* `correctAnswers`: a counter to keep track of the user's correct answers (initialized to 0).
2. The program enters a loop that runs for each question in the quiz:
	* It generates two random numbers between 0 and 9 (`num1` and `num2`).
	* It constructs a prompt string with the question number and the two numbers.
	* It uses the `pyinputplus` library to input a string from the user, validating it against a regular expression that matches the correct answer (`num1 * num2`).
	* If the