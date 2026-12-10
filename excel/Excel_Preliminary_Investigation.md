# Excel Preliminary Investigation
    This section of the project focuses on analyzing and formatting data prior to conducting anaysis and visualizations

## Objective
1. Data Investigation
2. Data Cleaning

## Key Actions

Process|Result| |
---|---|---
Convert Data into Table|Table Name: Raw Data|
Remove Duplicates|0 duplicates found|
| | |
Record Unique Counts|Columns|Count
| |Order_ID|6576 
| |Customer_ID|500
| |Order_ID ~ Customer_ID ~ Product| 1 Count per combination<hr>19321 Total Count
| | |
Conditional Formatting|Missing Values|Festival<hr>Promotion Type
| | |

Missing Values Count|Field|Non-Missing|Missing
---|---|---|---
| |Festival|3315|16006
| |Promotion Type|5495|13826

![alt text](images/ValueCounts.png)
![alt text](images/ValueCountsCombo.png)

Missing Values Validation|Column|Calculated Field|Count|
---|---|---|---
| |Festival|No Festival ~ Promotion Type<hr>Promotion Type w/o Festival<hr>Total|12907<hr>3098<hr>16006
| |Promotion Type|No Festival ~ Promotion Type<hr>Festival w/o Promotion Type<hr>Total|12907<hr>918<hr>13826

![alt text](images/ValueCountsValidation.png)