### Interactions for standard deviation

_Interaction 1_

| **User**   | What is the standard deviationof the column {col} in the file {file}?  |
|---|---|
| **Mycroft**   | The standard deviation of the column {col} is {std}.  |


_Interaction 2_

| **User**   | What is the standard deviationof the column {col} from row {row1} to row {row2} in the file {file}?  |
|---|---|
| **Mycroft**   | The standard deviationis {std}.  |


_Interaction 3_

| **User**   | tell me the standard deviation of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The standard deviation of the column {col} is {std}.  |


_Interaction 4_

| **User**   | tell me the standard deviation of the column {col} from row {row1} to row {row2} in the file {file} |
|---|---|
| **Mycroft**   | The standard deviation is {std}.  |


<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the standard deviation with valid rows|