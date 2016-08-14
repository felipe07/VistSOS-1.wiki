This section contains a list of pending features to be implemented and a list of bugs discovered during the development of VistSOS as a sponsored project by istSOS during the Google Summer of Code 2016. 

## Features

| Code | Description                           |
| :--- | :------------------------------------ |
| F001 | Return user friendly message/image when getObservations call returns no data. |
| F002 | Parameterize range color for multiple bar histogram. |
| F003 | Add support for more than one server. |
| F004 | Add support for more than one offering. |
| F005 | Implement cumulative histogram. |
| F006 | Implement histogram divided in parts. |
| F007 | Implement series and stats with buffers (historic average, historic min - max area and historic 30% interval). |

## Bugs

| Code | Description                           | Component | Frequency |
| :--- | :------------------------------------ | :---------| :----------------------|
| B001 | Tooltip does not appear at the beginning of the line | line chart. | Not always, depends on the time range of the chart. |
| B002 | Multiple bar histogram appears out of order if a procedure does not have aggregate for a specific period. | histogram chart. | Always if the described conditions are present. |
