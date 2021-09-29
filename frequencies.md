### Interactions of frequencies (absolute/relative)

| **User**  | (what/which) {freq_kind} frequency has the value {val} of {col} in {file}?  |
|---|---|
| **Mycroft**  | The {freq_kind} frequency is {frequency}  |

| **User**  | (what/which) {freq_kind} frequency has the value {val} (row {lower} until (row |){upper} of (the column |){colname} of {col} in {file}?  |
|---|---|
| **Mycroft**  | The {freq_kind} frequency is {frequency}  |

<br>
valid {freq_kind}: absolute or relative

<br>
<br>

**Error Handling**
| Error | Dialog |
|---|---|
|FileNotFound| I'm sorry, I couldn't find the file. Make sure that the file is in the folder Statistant and ask me again.|
|No such column| I'm sorry, I couldn't find the column {col}. Please tell me the column name again.|
|IndexError| I'm sorry, row {row1} does not exist. Please ask me again for telling you the frequency with a valid row.|