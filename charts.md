### Interactions for visualizing Charts

valid charttypes: histogram, bar chart, line chart, scatterplot, boxplot

_Interaction 1_
|  **User 1.0**   | Draw / make / create a {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |
|---|---|
|  **Mycroft 1.0**   | Ok, I will create a {charttype}. Would you like to do some adjustments on the {charttype}? |
|  **User 1.1**   | No. |
|  **Mycroft 1.1**   | Alright, here is your {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |


_Interaction 2_
|  **User 2.0**   | Draw / make / create a {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |
|---|---|
|  **Mycroft 2.0**   | Ok, I will create a {charttype}. Would you like to do some adjustments on the {charttype}? |
|  **User 2.1**   | Yes. |
|  **Mycroft 2.1**   | Alright, what would you like to adjust? |
|  **User 2.2**   | The Titel / The Axis-labels / The colour / The scale interval  |
|  **Mycroft 2.2**   | Okay, {what should the title be / how should I name the x-axis AND how should I name the y-axis / which colour should the  {charttype} have / In which interval should the x-axis be scaled UND In which interval should the y-axis be scaled}? |
|  **User 2.3**   | {{title } ODER der the title should be {title} / {x_ax_label} and {y_ax_label} / {colour} / the x-axis should go from {x_ax_x_val} to {x_ax_y_val} and the y-axis should go from {y_ax_x_val} to {y_ax_y_val}} |
|  **Mycroft 2.3**   | The {element} was adjusted. Would you like to adjust something else? |
|  **User 2.4**   | If No -> Mycroft 1.1; If Yes -> Mycroft 2.1 |


_Interaction 3_
|  **User 3.0**   | Draw / make / create a {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |
|---|---|
|  **Mycroft 3.0**   | Ok, I will create a {charttype}. Would you like to do some adjustments on the {charttype}? |
|  **User 3.1**   | What can I adjust? |
|  **Mycroft 3.1**   | Glad you ask. You can adjust the title, the axis labels, the colour or the scale interval of the axis. Would you like to adjust something? |
|  **User 3.2**   | No. |
|  **Mycroft 3.2**   | Alright, here is your {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |


_Interaction 4_
|  **User 4.0**   | Draw / make / create a {charttype} with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file}. |
|---|---|
|  **Mycroft 4.0**   | Ok, I will create a {charttype}. Would you like to do some adjustments on the {charttype}? |
|  **User 4.1**   | What can I adjust? |
|  **Mycroft 4.1**   | Glad you ask. You can adjust the title, the axis labels, the colour or the scale interval of the axis. Would you like to adjust something? |
|  **User 4.2**   | Yes. |
|  **Mycroft 4.2**   | Alright, what would you like to adjust? |
|  **User 4.3**   | The Titel / The Axis-labels / The colour / The scale interval  |
|  **Mycroft 4.3**   | Okay, {what should the title be / how should I name the x-axis AND how should I name the y-axis / which colour should the  {charttype} have / In which interval should the x-axis be scaled UND In which interval should the y-axis be scaled}? |
|  **User 4.4**   | {{title } ODER der the title should be {title} / {x_ax_label} and {y_ax_label} / {colour} / the x-axis should go from {x_ax_x_val} to {x_ax_y_val} and the y-axis should go from {y_ax_x_val} to {y_ax_y_val}} |
|  **Mycroft 4.4**   | The {element} was adjusted. Would you like to adjust something else? |
|  **User 4.5**   | If No -> Mycroft 1.1; If Yes -> Mycroft 2.1 |

### Error Handling

* I`m sorry, which file should I use for the {charttype}?
* I´m sorry, which column should I use for the x-axis and which column for the y-axis for the {charttype}?
* I´m sorry, from which file should I use which column for the x-axis and which column for the y-axis?
* I´m sorry, this adjustment is not possible. Would you like to adjust something else?


