### Interactions for visualizing Charts

valid charttypes: histogram, bar chart, line chart, scatterplot, boxplot

If you want to plot a chart with just one axis, just say "none" at one of the axis.

_Interaction 1_
|  **User 1.0**   | (draw / create) a {chart_type} of (the file) {file} |
|---|---|
|  **Mycroft 1.0**   | (Okay / Fine / Alright / Sure), which column should i use for the x-axis? |
|  **User 1.1**   | {colname_x} |
|  **Mycroft 1.1**   | (Okay / Fine / Alright / Sure), and which column should i use for the y-axis? |
|  **User 1.2**   | {colname_y}|
|  **Mycroft 1.2**   | (Okay / Fine / Alright / Sure), Would you like to do some adjustments on the {charttype}? |
|  **User 1.3**   | No. |
|  **Mycroft 1.3**   | (Okay / Fine / Alright / Sure), here is your {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |


_Interaction 2_
|  **User 2.0**   | (draw / create) a {chart_type} of (the file) {file} |
|---|---|
|  **Mycroft 2.0**   | (Okay / Fine / Alright / Sure), which column should i use for the x-axis? |
|  **User 2.1**   | {colname_x} |
|  **Mycroft 2.1**   | (Okay / Fine / Alright / Sure), and which column should i use for the y-axis? |
|  **User 2.2**   | {colname_y}|
|  **Mycroft 2.2**   | (Okay / Fine / Alright / Sure), Would you like to do some adjustments on the {charttype}? |
|  **User 2.3**   | Yes. |
|  **Mycroft 2.3**   | Alright, what would you like to adjust? |
|  **User 2.4**   | The Titel / The Axis labels / The color / the scale of the axis  |
|  **Mycroft 2.4**   | (Okay / Fine / Alright / Sure), {what should the title be / how should I name the x-axis AND how should I name the y-axis / which colour should the  {charttype} have / In which interval should the x-axis be scaled UND In which interval should the y-axis be scaled}? |
|  **User 2.5**   | {title } / {x_ax_label} AND {y_ax_label} / {color} / x should go from {x_ax_x_val} to {x_ax_y_val} AND y should go from {y_ax_x_val} to {y_ax_y_val} |
|  **Mycroft 2.5**   | (Okay / Fine / Alright / Sure), would you like to do some more adjustments on the {charttype}? |
|  **User 2.6**   | If No -> Mycroft 1.3; If Yes -> Mycroft 2.3 |


_Interaction 3_
|  **User 3.0**   | (draw / create) a {chart_type} of (the file) {file} |
|---|---|
|  **Mycroft 3.0**   | (Okay / Fine / Alright / Sure), which column should i use for the x-axis? |
|  **User 3.1**   | {colname_x} |
|  **Mycroft 3.1**   | (Okay / Fine / Alright / Sure), and which column should i use for the y-axis? |
|  **User 3.2**   | {colname_y}|
|  **Mycroft 3.2**   | (Okay / Fine / Alright / Sure), Would you like to do some adjustments on the {charttype}? |
|  **User 3.3**   | What can I adjust? |
|  **Mycroft 3.3**   | Glad you ask. You can adjust the title, the axis labels, the color or the scale of the axis. Would you like to adjust something? |
|  **User 3.4**   | No. |
|  **Mycroft 3.4**   | (Okay / Fine / Alright / Sure), here is your {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |


_Interaction 4_
|  **User 4.0**   | (draw / create) a {chart_type} of (the file) {file} |
|---|---|
|  **Mycroft 4.0**   | (Okay / Fine / Alright / Sure), which column should i use for the x-axis? |
|  **User 4.1**   | {colname_x} |
|  **Mycroft 4.1**   | (Okay / Fine / Alright / Sure), and which column should i use for the y-axis? |
|  **User 4.2**   | {colname_y}|
|  **Mycroft 4.2**   | (Okay / Fine / Alright / Sure), Would you like to do some adjustments on the {charttype}? |
|  **User 4.3**   | What can I adjust? |
|  **Mycroft 4.3**   | Glad you ask. You can adjust the title, the axis labels, the colour or the scale of the axis. Would you like to adjust something? |
|  **User 4.4**   | Yes. |
|  **Mycroft 4.4**   | (Okay / Fine / Alright / Sure), what would you like to adjust? |
|  **User 4.5**   | The Titel / The Axis labels / The color / the scale of the axis  |
|  **Mycroft 4.5**   | (Okay / Fine / Alright / Sure), {what should the title be / how should I name the x-axis AND how should I name the y-axis / which colour should the  {charttype} have / In which interval should the x-axis be scaled UND In which interval should the y-axis be scaled}? |
|  **User 4.6**   | {title } / {x_ax_label} AND {y_ax_label} / {color} / x should go from {x_ax_x_val} to {x_ax_y_val} AND y should go from {y_ax_x_val} to {y_ax_y_val} |
|  **Mycroft 4.6**   | (Okay / Fine / Alright / Sure), would you like to do some more adjustments on the {charttype}? |
|  **User 4.7**   | If No -> Mycroft 1.3; If Yes -> Mycroft 2.3 |

### Error Handling

* I'm sorry, I couldn't find the file {filename}. Make sure that the file is in the folder Statistant with a unique name and ask me again.
* I'm sorry, I couldn't identify the file {filename} because it has no unique name. Make sure that the file has a unique name and ask me again.
* I'm sorry, column {colname_x} or {colname_y} does not exist. Please ask me again for calculating the {func} with a valid column.
* I'm sorry, {chart_type} is not a valid charttype.
* I´m Sorry, this color is not available
* Sorry, I could not understand that.
* Sorry, that adjustment is not available. You can rather adjust the title, the axis labels, the colour or the scale of the axis.


