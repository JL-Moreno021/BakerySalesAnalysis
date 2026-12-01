# Bakery Sales Dataset
    Preliminary Investigation

## Objective
    Discover, Analyze, and Prepare dataset before performing data analysis

## Deliverables
1. Data Importation
2. Data Preliminary Investigation
3. Handling Missing Values


## Key Findings

### Summary of Findings

    The dataset have 40 columns and 19321 unique rows. Each row's uniqueness is based on order_id, customer_id, and product. 

    The dataset contains string, continuous, and discrete values.

    Close to 83% of total records have missing festival values and approximately 72% of total records have missing promotion type values.

    Nearly 67% of the total records have missing festival and promotion type value.

    Records with missing festival but availed a promotion are transactions made during either of the ff.
        Clearance Sale
        Weekend Sale
        Combo Sale
        Flash Sale
    
    Records with missing promotion types but are transactions made during active promotions either products are out-of-stock or promo is unavailable during the transaction.

### Full Findings

|Data Importation| |
---|---
File Type|CSV
File Name|bakery_sales.csv

Preliminary Investigation| | |
---|---|---
Dimension|Columns<hr>Records|40<hr>19321
Data Types|float<hr>int<hr>str
Missing Values|Festival<hr>Promotion Type|16006<hr>13826
Duplicate Records| |0

Invesigating Festival Values| | |
---|---|---
No Promotion Type|Record|12908
With Promotion Type|Record|3098
Active Promotion Types|Clearance<hr>Weekend<hr>Combo<hr>Flash Sale

Investigating Promotion Type Values| | |
---|---|---
No Festival|Record|12908
With Festival|Record|918
Active Festivals|New Year<hr>Replublic Day<hr>Holi<hr>Eid<hr>Independence Day<hr>Ganesh Chaturthi<hr>Dussera<hr>Diwali<hr>Christmas