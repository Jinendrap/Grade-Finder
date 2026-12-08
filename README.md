# Grade Finder

Paste the LMS gradebook text for your whole batch, pick your name, and get your estimated grade under relative grading.

> The screenshots below use **made-up sample students**, not real batch data.

## How to use

1. Copy the full gradebook text from the LMS and paste it into the **LMS text** box.
2. Type your name and pick it from the list.
3. Click **Find my grade**.

| 1. Empty tool | 2. Data pasted, name entered |
|---|---|
| ![Empty tool](ss/1-empty.png) | ![Pasted data](ss/2-pasted.png) |

## Result

Shows your letter grade, grade point, rank, percentile and the grade cutoffs for the batch.

![Result](ss/3-result.png)

## Full batch ranking

Expand **Full batch ranking** to see every student's marks, percentage and grade.

![Full ranking](ss/4-full-ranking.png)

## How grades are decided

- Each student's **Course total** is read from the pasted text and converted to a **percentage**, so students graded out of 50 and 60 are compared fairly.
- Students with no marks (Course total is `-`) are excluded and listed under the text box.
- Students are ranked by percentage. Equal percentages share a rank and get the **higher** grade.
- Grade bands, by share of the batch from the top:

| Grade | Points | Band |
|---|---|---|
| O | 10 | Top 3% |
| A+ | 9 | Next 12% |
| A | 8 | Next 21% |
| B+ | 7 | Next 28% |
| B | 6 | Next 21% |
| C | 5 | Next 12% |
| P | 4 | Bottom 3% |

- Optional **Fail below (%)** gives an F under that percentage. It is off by default.

## Assumptions

- The exact rounding at each band boundary is assumed, so results near a cutoff are estimates.
- Zero scorers are counted in the ranking.

Note: I have made this using the rules of SIU and SCMS Pune, the rules might change for your college check once before using.

Imp: This is not an official tool by any university, this is a private project created to estimate the grades. the result it shows is not final. This tool can make mistake, please double check the responses.
