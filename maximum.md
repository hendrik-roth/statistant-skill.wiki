### Interactions for maximum
> originally not planned feature

> **NOTE:** Due to a collision with another skill, we had to name the maximum in the interactions "top value"

_Interaction 1_

| **User**   | What is the top value of the column {col} in the file {file}?  |
|---|---|
| **Mycroft**   | The top value is {max}.  |


_Interaction 2_

| **User**   | What is the top value of row {row1} until {row2} of {col} in {file}?  |
|---|---|
| **Mycroft**   | The top value is {max}.  |


_Interaction 3_

| **User**   | tell me the top value of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The top value is {max}.  |


_Interaction 4_

| **User**   | tell me the top value of row {row1} until {row2} of {col} in {file} |
|---|---|
| **Mycroft**   | The top value is {max}.  |


<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the smallest value with valid rows|