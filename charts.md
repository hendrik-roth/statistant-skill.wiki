### Interactions for visualizing Charts

valid charttypes: histogram, bar chart, line chart, scatterplot, boxplot

_Interaction 1_
|  **User 1.0**   | Draw / make / create a {charttype} with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file}. |
|---|---|
|  **Mycroft 1.0**   | Would you like to do some adjustments on the {charttype}? |
|  **User 1.1**   | No. |
|  **Mycroft 1.1**   | (Okay / Fine / Alright / Sure), here is your {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |


_Interaction 2_
|  **User 2.0**   | Draw / make / create a {charttype} with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file}. |
|---|---|
|  **Mycroft 2.0**   | Would you like to do some adjustments on the {charttype}? |
|  **User 2.1**   | Yes. |
|  **Mycroft 2.1**   | Alright, what would you like to adjust? |
|  **User 2.2**   | The Titel / The Axis labels / The color / the scale of the axis  |
|  **Mycroft 2.2**   | (Okay / Fine / Alright / Sure), {what should the title be / how should I name the x-axis AND how should I name the y-axis / which colour should the  {charttype} have / In which interval should the x-axis be scaled UND In which interval should the y-axis be scaled}? |
|  **User 2.3**   | {title } / {x_ax_label} AND {y_ax_label} / {color} / x should go from {x_ax_x_val} to {x_ax_y_val} AND y should go from {y_ax_x_val} to {y_ax_y_val} |
|  **Mycroft 2.3**   | (Okay / Fine / Alright / Sure), would you like to do some more adjustments on the {charttype}? |
|  **User 2.4**   | If No -> Mycroft 1.1; If Yes -> Mycroft 2.1 |


_Interaction 3_
|  **User 3.0**   | Draw / make / create a {charttype} with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file}. |
|---|---|
|  **Mycroft 3.0**   | Would you like to do some adjustments on the {charttype}? |
|  **User 3.1**   | What can I adjust? |
|  **Mycroft 3.1**   | Glad you ask. You can adjust the title, the axis labels, the color or the scale of the axis. Would you like to adjust something? |
|  **User 3.2**   | No. |
|  **Mycroft 3.2**   | (Okay / Fine / Alright / Sure), here is your {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |


_Interaction 4_
|  **User 4.0**   | Draw / make / create a {charttype} with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file}. |
|---|---|
|  **Mycroft 4.0**   | Ok, I will create a {charttype}. Would you like to do some adjustments on the {charttype}? |
|  **User 4.1**   | What can I adjust? |
|  **Mycroft 4.1**   | Glad you ask. You can adjust the title, the axis labels, the colour or the scale of the axis. Would you like to adjust something? |
|  **User 4.2**   | Yes. |
|  **Mycroft 4.2**   | (Okay / Fine / Alright / Sure), what would you like to adjust? |
|  **User 4.3**   | The Titel / The Axis labels / The color / the scale of the axis  |
|  **Mycroft 4.3**   | (Okay / Fine / Alright / Sure), {what should the title be / how should I name the x-axis AND how should I name the y-axis / which colour should the  {charttype} have / In which interval should the x-axis be scaled UND In which interval should the y-axis be scaled}? |
|  **User 4.4**   | {title } / {x_ax_label} AND {y_ax_label} / {color} / x should go from {x_ax_x_val} to {x_ax_y_val} AND y should go from {y_ax_x_val} to {y_ax_y_val} |
|  **Mycroft 4.4**   | (Okay / Fine / Alright / Sure), would you like to do some more adjustments on the {charttype}? |
|  **User 4.5**   | If No -> Mycroft 1.1; If Yes -> Mycroft 2.1 |

### Error Handling

* I'm sorry, I couldn't find the file {filename}. Make sure that the file is in the folder Statistant with a unique name and ask me again.
* I'm sorry, I couldn't identify the file {filename} because it has no unique name. Make sure that the file has a unique name and ask me again.
* I'm sorry, column {colname} does not exist. Please ask me again for calculating the {func} with a valid column.
* I'm sorry, {chart_type} is not a valid charttype.
* I´m Sorry, this color is not available
* Sorry, I could not understand that.
* Sorry, that adjustment is not available. You can rather adjust the title, the axis labels, the colour or the scale of the axis.


