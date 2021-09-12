### Interactions to visualize a lorenz curve

_Interaction 1_
|  **User 1.0**   | (Draw / make / create) a lorenz curve of column {colname} of the file {file}. |
|---|---|
|  **Mycroft 1.0**   | Ok, I will create a lorenz curve. Would you like to give the lorenz curve a title? |
|  **User 1.1**   | No. |
|  **Mycroft 1.1**   | (Okay / Fine / Alright / Sure), here is your lorenz curve with the values of column {col_x} of the file {file}. |


_Interaction 2_
|  **User 2.0**   | (Draw / make / create) a lorenz curve of column {colname} of the file {file}. |
|---|---|
|  **Mycroft 2.0**   | Ok, I will create a lorenz curve. Would you like to give the lorenz curve a title? |
|  **User 2.1**   | Yes. |
|  **Mycroft 2.1**   | (Okay / Fine / Alright / Sure), what should the title be? |
|  **User 2.2**   | {title} |
|  **Mycroft 2.2**   | (Okay / Fine / Alright / Sure), here is your lorenz curve with the values of column {col_x} of the file {file}. |

### Error Handling

* I'm sorry, I couldn't find the file {filename}. Make sure that the file is in the folder Statistant with a unique name and ask me again.
* I'm sorry, I couldn't identify the file {filename} because it has no unique name. Make sure that the file has a unique name and ask me again.
* I'm sorry, column {colname} does not exist. Please ask me again for calculating the lorenz curve with a valid column.
* Sorry, I could not understand that.