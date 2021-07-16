|**User**   | May I give you a hypothesis?  |
|---|---|
|**Mycroft**   | Of course. What is your hypothesis?  |
|**User**   | {hypothesis}  |
|**Mycroft**   | To check this hypothesis, I need the filename. What ist the filename?  |
|**User**   | {filename}  |
|**Mycroft**   | {answer}   |

<br>

**valid hypothesis**
| {hypothesis}  | kind of test  | {answer}
|---|---|---|
| {attr} corresponds to the population  | 1-sample-test  | {attr_1} {correespond or !correspond} to the population
| {attr_1} and {attr_2} are equal  | 2-sample-test  | {attr_1} and {attr_2} are {equal or !equal}
| There is a difference between {attr_1} and {attr_2} | paired-sample-test  | There {is or !is} a difference between {attr_1} and {attr_2}
| {attr_1} and {attr_2} are independent | chi-squared-test | {attr_1} and {attr_2} {are or !are} independent


<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column (attr_1)| I'm sorry, I couldn't find the attribute{attr_1} in the file. Please tell me your hypothesis again.|