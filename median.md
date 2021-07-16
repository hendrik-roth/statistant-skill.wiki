### Interactions for median

_Interaction 1_

| **User**   | What is the median of the column {col} in the file {file}?  |
|---|---|
| **Mycroft**   | The median of the column {col} is {median}.  |


_Interaction 2_

| **User**   | What is the median of the column {col} from row {row1} to row {row2} in the file {file}?  |
|---|---|
| **Mycroft**   | The medain is {median}.  |


_Interaction 3_

| **User**   | tell me the median of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The median of the column {col} is {median}.  |


_Interaction 4_

| **User**   | tell me the median of the column {col} from row {row1} to row {row2} in the file {file} |
|---|---|
| **Mycroft**   | The median is {median}.  |

<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the median with valid rows|