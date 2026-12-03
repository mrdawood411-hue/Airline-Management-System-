# Airline Management System - Open-Ended Lab

**Name:** Daoud Younas
**Roll ID:** FA-26/BS DS/030
**Program:** Bachelor in Data Science, Semester 1, Section A
**University:** Lahore Garrison University
**Repository link:** [https://github.com/mrdawood411-hue/Airline-Management-System-](https://github.com/mrdawood411-hue/Airline-Management-System-)

## Project overview

This project analyses the operations of a small domestic airline using a spreadsheet workbook. The analysis covers passenger load, route performance, estimated revenue, booking and payment status, booking channels, and expenses. Based on the results, it gives management three recommendations.

## Files in this repository

| File | Description |
|------|-------------|
| `Airline-Management-System-Lab.xlsx` | The complete workbook: data, analysis, charts and recommendations |
| `README.md` | This file |

## Workbook structure

| Sheet | Contents |
|-------|----------|
| **Flights** | 24 flights: date, origin, destination, aircraft, seat capacity, passengers, average fare, status. Extra formula columns: route, load factor, estimated revenue, expenses and operating result per flight |
| **Bookings** | 77 bookings: booking ID, flight ID, passenger, class, ticket amount, payment status, booking channel |
| **Expenses** | 116 expense records: expense ID, flight ID, category, amount |
| **Analysis** | Key figures, expense, route, status, channel and class tables, findings, assumptions and recommendations. All values are formulas linked to the data sheets |
| **Charts** | Six charts, each with a short explanation |

## Method

1. **Prepared the data:** applied consistent formatting, header styling, filters and frozen header rows. No records were deleted.
2. **Calculated:** used formulas such as `SUM`, `SUMIFS`, `COUNTIF`, `AVERAGEIFS`, `INDEX` and `MATCH`. Load factor is passengers divided by seat capacity. Estimated revenue is passengers multiplied by average fare.
3. **Summarised:** built tables by route, flight status, booking channel, class and expense category.
4. **Visualised:** created six charts with titles and axis labels, plus a short explanation under each.
5. **Recommended:** wrote three recommendations backed by numbers from the analysis.

## Assumptions

- Cancelled flights earn no revenue, but their expenses are still counted as real costs.
- Delayed flights are treated as operated flights and earn revenue.
- Booking value is shown as Paid, Pending and Refunded separately. Only Paid is treated as money actually received.
- Load factor is shown for all flights and for operated flights only.
- The Bookings sheet does not add up to each flight's passenger count, so revenue estimates use the Flights sheet (passengers x average fare).
- The data in the workbook is a sample dataset prepared for this lab.

## Key results

| Measure | Result |
|---------|--------|
| Total passengers | 2,612 |
| Overall load factor | 76.4% (84.8% on operated flights) |
| Estimated flight revenue | PKR 64,114,100 |
| Total expenses | PKR 72,681,000 |
| Estimated operating result | PKR -8,566,900 (loss) |
| Busiest route | Lahore - Karachi (627 passengers) |
| Most used booking channel | Mobile App (29 of 77 bookings) |
| Largest expense category | Fuel (about 42.7% of expenses) |
| Flights delayed or cancelled | 8 of 24 (33.3%) |

## Recommendations

1. **Rebalance route capacity.** Karachi - Lahore has a load factor of only 31.5% and loses about PKR 3.64M, while Lahore - Karachi runs at 87.1%. Reduce frequencies or use a smaller aircraft on Karachi - Lahore, and keep or add capacity on Lahore - Karachi.
2. **Control costs on high-cost routes.** Fuel is 42.7% of all expenses, and Multan - Islamabad spends about PKR 11.1M against PKR 6.9M revenue. Review aircraft choice, fuel purchasing and fares on this route.
3. **Reduce disruption and chase payments.** A third of flights were delayed or cancelled, and delayed flights have a lower load factor. Pending bookings total PKR 477,300, so set up payment follow-up and review the cancellation and refund process.

## How to use

Repository: [https://github.com/mrdawood411-hue/Airline-Management-System-](https://github.com/mrdawood411-hue/Airline-Management-System-)

1. Download `Airline-Management-System-Lab.xlsx`.
2. Open it in Microsoft Excel (or any spreadsheet program that supports `.xlsx`).
3. Start with the **Analysis** sheet for the results, then the **Charts** sheet for the visuals.
4. Click any formula cell to see how the value is calculated.

## Tools used

- Microsoft Excel (formulas, tables and charts)
- Git and GitHub Desktop (version control and submission)
