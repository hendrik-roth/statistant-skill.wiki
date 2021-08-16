### Interactions for sum
> originally not planned feature
_Interaction 1_

| **User**   | What is the sum of {col} in file {file}?  |
|---|---|
| **Mycroft**   | The sum is {sum}.  |


_Interaction 2_

| **User**   | What is the sum of row {row1} until {row2} of {col} in {file}?  |
|---|---|
| **Mycroft**   | The sum is {sum}.  |


_Interaction 3_

| **User**   | tell me the sum of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The sum is {sum}.  |


_Interaction 4_

| **User**   | tell me the sum of row {row1} until {row2} of {col} in {file} |
|---|---|
| **Mycroft**   | The sum is {sum}.  |


<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the smallest value with valid rows|