### Interactions for cluster analysis


_Interaction 1_
|  **User 1.0**   | (Draw / Make / Create) a cluster analysis with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file} with {num_clusters} clusters |
|---|---|
|  **Mycroft 1.0**   | Would you like to do some adjustments on the the cluster analysis? |
|  **User 1.1**   | No. |
|  **Mycroft 1.1**   | (Okay / Fine / Alright / Sure), here is your cluster analysis with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file} with {num_clusters} clusters. |

_Interaction 2_
|  **User 2.0**   | (Draw / Make / Create) a cluster analysis with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file} with {num_clusters} clusters |
|---|---|
|  **Mycroft 2.0**   | Would you like to do some adjustments on the cluster analysis? |
|  **User 2.1**   | Yes. |
|  **Mycroft 2.1**   | (Okay / Fine / Alright / Sure), what would you like to adjust? |
|  **User 2.2**   | The Titel / The Axis-labels / The number of clusters |
|  **Mycroft 2.2**   | (Okay / Fine / Alright / Sure), {what should the title be / how should I name the x-axis AND how should I name the y-axis / how many clusters should I use for the visualization}? |
|  **User 2.3**   | {title } / {x_ax_label} AND {y_ax_label} / {num_clusters} |
|  **Mycroft 2.3**   | (Okay / Fine / Alright / Sure), would you like to do some more adjustments on the cluster analysis? |
|  **User 2.4**   | If No -> Mycroft 1.1; If Yes -> Mycroft 2.1 |


_Interaction 3_
|  **User 3.0**   | (Draw / Make / Create) a cluster analysis with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file} with {num_clusters} clusters |
|---|---|
|  **Mycroft 3.0**   | Would you like to do some adjustments on the chart of the cluster analysis? |
|  **User 3.1**   | What can I adjust? |
|  **Mycroft 3.1**   | Glad you ask. You can adjust the title, the axis labels or the number of clusters. Would you like to adjust something? |
|  **User 3.2**   | No. |
|  **Mycroft 3.2**   | (Okay / Fine / Alright / Sure), here is your cluster analysis with column {col_x} as the x-axis and column {col_y} as the y-axis of the file {file} with {num_clusters} clusters. |


_Interaction 4_
|  **User 4.0**   | (Draw / Make / Create) a cluster analysis with (column) {colname_x} as x and (column) {colname_y} as y of (the file) {file} with {num_clusters} clusters |
|---|---|
|  **Mycroft 4.0**   | Would you like to do some adjustments on the cluster analysis? |
|  **User 4.1**   | What can I adjust? |
|  **Mycroft 4.1**   | Glad you ask. You can adjust the title, the axis labels or the number of clusters. Would you like to adjust something? |
|  **User 4.2**   | Yes. |
|  **Mycroft 4.2**   | (Okay / Fine / Alright / Sure), what would you like to adjust? |
|  **User 4.3**   | The Titel / The Axis-labels / The number of clusters |
|  **Mycroft 4.3**   | (Okay / Fine / Alright / Sure), {what should the title be / how should I name the x-axis AND how should I name the y-axis / how many clusters should I use for the visualization}? |
|  **User 4.4**   | {title } / {x_ax_label} AND {y_ax_label} / {num_clusters} |
|  **Mycroft 4.4**   | (Okay / Fine / Alright / Sure), would you like to do some more adjustments on the cluster analysis?  |
|  **User 4.5**   | If No -> Mycroft 1.1; If Yes -> Mycroft 2.1 |

### Error Handling

* I'm sorry, I couldn't find the file {filename}. Make sure that the file is in the folder Statistant with a unique name and ask me again.
* I'm sorry, I couldn't identify the file {filename} because it has no unique name. Make sure that the file has a unique name and ask me again.
* I'm sorry, column {colname} does not exist. Please ask me again for calculating the {func} with a valid column.


