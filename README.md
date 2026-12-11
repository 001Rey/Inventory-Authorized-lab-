# Inventory-Authorized-lab-
# Inventory Authorized Lab: Task 01



**Intern:** Olusegun Olalekan Olaniyan | **Program:** Cyber Security Internship, Curriculum V2

**Data:** Fictional and synthetic. No real systems, accounts, or personal data.



## Purpose

Document the scope and asset owners of a fictional authorized lab, using the supplied alert log, and deliver an inventory with validation evidence.



## Tools

Google Sheets (free). No scripts or paid software.



## Files

|File / tab|Role|
|-|-|
|practice-data.csv / `original` tab|Untouched input (24 records, 6 fields)|
|`working` tab|Copy used for all formulas|
|`assumptions` tab|Input assumptions recorded before changes|
|`inventory` tab|**Deliverable:** asset inventory|
|`scope` tab|Lab scope statement|
|`validation` tab|Tests T01–T03|
|test\_T02\_missing, test\_T03\_violation tabs|Test inputs|
|Screenshots|Evidence for each test|

## 

## Workflow (original → output)



1. Imported practice-data.csv into `original`; left it unedited.
2. Duplicated it as `working`.
3. Recorded assumptions in `assumptions`.
4. Built `inventory` using COUNTIF, COUNTIFS, MINIFS and MAXIFS on `working`.
5. Wrote the `scope` statement.
6. Ran T01–T03 on separate copies and recorded results in `validation`.



## Inputs and assumptions

* Fields: alert\_id, timestamp, asset, event, severity, source.
* Timestamps are ISO 8601, UTC.
* Three assets: LAB-01, LAB-02, LAB-03.
* Owners ("Synthetic Owner A/B/C") and scope notes are invented by me because the data has no owner field. They are labeled synthetic.
* Missing values are flagged, never silently replaced.





## Results

|Asset|Owner (synthetic)|Alerts|High severity|First seen|Last seen|
|-|-|-|-|-|-|
|LAB-01|Synthetic Owner A|9|3|2026-01-01 10:00|2026-01-02 06:00|
|LAB-02|Synthetic Owner B|7|2|2026-01-01 11:00|2026-01-02 07:00|
|LAB-03|Synthetic Owner C|8|1|2026-01-01 08:00|2026-01-02 05:00|
|**Total**||**24**|**6**|||

## 

## Validation summary

|ID|Case|Result|
|-|-|-|
|T01|Normal input|\[PASS/FAIL]: total = 24|
|T02|Missing asset value|\[PASS/FAIL]: 3 assets listed ; total = 23; high\_severity total = 6|
|T03|Out-of-scope asset (LAB-99)|\[PASS/FAIL]: 3 assets listed ; total = 23; high\_severity total = 6|



Full expected, observed and evidence details are in the `validation` tab.

## 

## Limitations

* Only 24 records over about 24 hours, so this is a small sample.
* Owners and scope notes are fictional and not verified against any real source.
* Checks are manual in Google Sheets; there is no automated validation.
* The inventory covers only assets that appear in the alert log.

