### Interactions for mode

_Interaction 1_

| **User**   | What is the mode of the column {col} in the file {file}?  |
|---|---|
| **Mycroft**   | The mode of the column {col} is {mode}.  |


_Interaction 2_

| **User**   | What is the mode of the column {col} from row {row1} to row {row2} in the file {file}?  |
|---|---|
| **Mycroft**   | The mode is {mode}.  |


_Interaction 3_

| **User**   | tell me the mode of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The mode of the column {col} is {mode}.  |


_Interaction 4_

| **User**   | tell me the mode of the column {col} from row {row1} to row {row2} in the file {file} |
|---|---|
| **Mycroft**   | The mode is {mode}.  |

<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the mode with valid rows|