### Interactions for visualizing pie charts

_Interaction 1_
|  **User 1.0**   | (draw / give) me a pie chart with (column) {colname} of (the file) {file}. |
|---|---|
|  **Mycroft 1.0**   | Okay, I will create a pie chart. Would you like to give the pie chart a title? |
|  **User 1.1**   | No. |
|  **Mycroft 1.1**   | (Okay / Fine / Alright / Sure), here is your pie chart with the values of {colname} of the file {file} |


_Interaction 2_
|  **User 2.0**   | (draw / give) me a pie chart with (column) {colname} of (the file) {file}. |
|---|---|
|  **Mycroft 2.0**   | Okay, I will create a pie chart. Would you like to give the pie chart a title? |
|  **User 2.1**   | Yes. |
|  **Mycroft 2.1**   | Alright, what should the title be? |
|  **User 2.2**   | {title} |
|  **Mycroft 2.2**   | (Okay / Fine / Alright / Sure), here is your pie chart with the values of {colname} of the file {file} |

### Error Handling

* I'm sorry, I couldn't find the file {filename}. Make sure that the file is in the folder Statistant with a unique name and ask me again.
* I'm sorry, I couldn't identify the file {filename} because it has no unique name. Make sure that the file has a unique name and ask me again.
* I'm sorry, column {colname} does not exist. Please ask me again for calculating the piechart with a valid column.
* Sorry, I could not understand that.
