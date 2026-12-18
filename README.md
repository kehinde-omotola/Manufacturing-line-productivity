# Manufacturing Line Productivity, Downtime And Operational Efficiency Analysis
## Project overview
This project analyzes a soda bottling production line using Power BI. It
measures production efficiency against product-specific minimum batch
times, explores recorded downtime, and compares performance across
operators and products.
Tools: Power BI Desktop, Power Query and DAX.  


## Data preparation
### Imported the four workbook tables into Power Query.
### Checked the production table for missing values and duplicate batch IDs. 
### The inspected table had 38 records, no missing values in the production fields and no duplicate batch IDs.
### Set date, time, text and numeric data types.
### Combined Date with Start Time and End Time to create full datetime values.
### Adjusted end datetimes by one day when the end time was earlier than the start time, so batches crossing midnight were calculated correctly.
### Calculated actual production minutes from the elapsed datetime.
### Merged the Products table into Production using Product to bring in Flavor, Size and Min batch time.
### Calculated excess production minutes as actual production minutes minus minimum batch time.
### In Table Downtime, Use first row as headers, promoted the row containing `Batch` and factor IDs, and unpivoted the factor columns.
### Removed blank downtime cells from the event-level table and merged Downtime Factors to add descriptions and the Operator Error classification.
### Blank downtime cells were treated as no downtime recorded for that factor. This does not prove that no unrecorded delay occurred.

## Data model
Create these one-to-many relationships: - `Products[Product]` →
`Production[Product]` - `Production[Batch]` → `Downtime[Batch]` -
`Downtime Factors[Factor]` → `Downtime[Factor]`
Use single-direction filtering from the one side to the many side.
## Key calculations
## Actual Production Minutes: End DateTime − Start DateTime, in minutes.
## Standard Production Minutes: product-specific `Min batch time`.
## Excess Production Minutes: Actual Production Minutes − Min batch
time.
## Production Efficiency (%): (Total Standard Production Minutes ÷ Total Actual Production Minutes) × 100.
## Total Downtime Minutes: sum of the unpivoted Downtime Minutes column.

# Dashboard pages
## 1. Production Overview
<img width="614" height="341" alt="Screenshot 2026-12-18 212526" src="https://github.com/user-attachments/assets/0271515f-67d5-42be-92bb-f1cc7bcd6a7f" />

## 2. Downtime Analysis
<img width="603" height="340" alt="Screenshot 2026-12-18 212545" src="https://github.com/user-attachments/assets/95196162-3ceb-4638-9cc4-45e8d5510bf9" />

## 3. Operator Performance
<img width="608" height="340" alt="Screenshot 2026-12-18 212605" src="https://github.com/user-attachments/assets/59f0e75d-c647-46ae-9ac8-b0d2baf801be" />

## 4. Product Performance
<img width="605" height="345" alt="Screenshot 2026-12-18 212622" src="https://github.com/user-attachments/assets/0160b05a-3b7b-4bb6-b5d9-78b38f90751e" />

# Main findings
### 38 batches were recorded.
### 3,858 minutes of actual production time were recorded against 2,470 minutes of standard production time.
### Total excess production time was 1,388 minutes.
### Overall production efficiency was 64.0%.
### Total recorded downtime was 1,388 minutes across 61 nonblank downtime entries and 35 batches.
### Machine adjustment was the largest downtime factor at 332 minutes (23.9%).
### Machine failure contributed 254 minutes (18.3%) and inventory shortage contributed 225 minutes (16.2%).
### The three leading factors accounted for 811 minutes (58.4%) of downtime.
### CO-600 had the largest recorded downtime total at 494 minutes, and it also had the highest production volume with 15 batches.
### LE-600 had the highest efficiency among products with more than one batch at 68.1%.
### OR-600 had the lowest observed product efficiency at 44.4%, but this was based on one batch only.
### The supplied factor table classifies six categories as operator-related. These categories accounted for 776 minutes (55.9%) of recorded downtime.
### In this dataset, excess production time and recorded downtime reconcile to the same total and also match batch by batch.

# Recommendations
### Investigate machine adjustments and failures through maintenance records and equipment-level checks.
### Review inventory planning and line-side material availability.
### Standardize batch changeover and setup procedures.
### Strengthen batch coding and label verification checks.
### Review high-overrun batches and their associated downtime factors.
### Use operator-related classifications for process improvement and coaching, not individual blame.

## Limitations
The dataset contains only 38 batches over a short period.
Operator batch counts and product assignments differ, so operator
comparisons are descriptive rather than conclusive.
OR-600 has only one batch, making its efficiency result unstable.
Blank downtime cells indicate no downtime recorded in the source,
not necessarily no event.
No production records are present for 1 September 2024.
The findings should not be generalized as long-term manufacturing
performance.
