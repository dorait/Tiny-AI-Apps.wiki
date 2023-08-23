Helps a student practice for a Python interview.
* The bot asks questions (beginner, intermediate, pro)
* Student asnwers questions 
* The bot assesses student's performance and provides a score and suggests reading material

Notes:
- Can be theory or coding questions
- Questions are randomized
- A student can take the practice any number of times

Constraints
- Cannot use any foundation model like ChatGPT API or LLama.

Scenarios

-Bot: Hi, Dorai, welcome to Interview Practice Bot. How many years of coding experience do you have in Python?
- Dorai: three [comment it could be 3 or Three or 2.5]
- Bot: Great. Let me first ask you a few conceptual questions followed by coding questions
- Dorai: Ok
- What topics are you most familar with?
- assigment, comparison, strings, lists, dictionaries, sets, for, while, defining functions, using functions
- Dorai: strings, lists and dictionaries
- Bot: Write a small function to split a string using end of sentence punction marks "?.!" ?
- Dorai : Yes
- Dorai <code>
...
- This goes on with various topics and the coding tests based on the user experience and the user is assigned a level
- At the end the user is displayed vector of topic knowledge of people with similar experience (this does not happen unless we have at least one user at the same level. 
- Suggested levels are 1 to 5 (1 being <one year experience> 2 being 2-3 etc.) #discuss


