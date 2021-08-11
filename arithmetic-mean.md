### Interactions for arithmethic mean/average

_Interaction 1_

| **User**   | What is the average of the column {col} in the file {file}?  |
|---|---|
| **Mycroft**   | The average is {avg}.  |


_Interaction 2_

| **User**   | What is the average of row {row1} until row {row2} of {col} in {file}?  |
|---|---|
| **Mycroft**   | The average is {avg}.  |


_Interaction 3_

| **User**   | tell me the average of the column {col} in the file {file}  |
|---|---|
| **Mycroft**   | The average is {avg}.  |


_Interaction 4_

| **User**   | tell me the average of row {row1} until row {row2} of {col} in {file}? |
|---|---|
| **Mycroft**   | The average is {avg}.  |

_Interaction 5_

| **User**   | tell me the average of row {row1} and row {row2} of {col} in {file}? |
|---|---|
| **Mycroft**   | The average is {avg}.  |

_Interaction 6_

| **User**   | tell me the average of row {row1} and row {row2} of {col} in {file}? |
|---|---|
| **Mycroft**   | The average is {avg}.  |

<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} to {row2} does not exist. Please ask me again for calculating the average with valid rows|