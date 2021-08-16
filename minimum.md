### Interactions for minimum
> originally not planned feature
 
> **NOTE:** Due to a collision with another skill, we had to name the minimum in the interactions "smallest value"

_Interaction 1_

| **User**   | What is the smallest value of the column {col} in the file {file}?  |
|---|---|
| **Mycroft**   | The smallest value is {min}.  |


_Interaction 2_

| **User**   | What is the smallest value of row {row1} until {row2} of {col} in {file}?  |
|---|---|
| **Mycroft**   | The smallest value is {min}.  |


_Interaction 3_

| **User**   | tell me the smallest value of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The smallest value is {min}.  |


_Interaction 4_

| **User**   | tell me the smallest value of row {row1} until {row2} of {col} in {file} |
|---|---|
| **Mycroft**   | The smallest value is {min}.  |


<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the smallest value with valid rows|