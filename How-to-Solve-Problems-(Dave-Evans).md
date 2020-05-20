## The Problem

Given your birthday and the current date, calculate your age in days. Compensate for leap days. Assume that the birthday and current date are correct dates (and no time travel). Simply put, if you were born 1 Jan 2012 and todays date is 2 Jan 2012 you are 1 day old.

## Understand the problem
* Dont Panic!
* understand all possible inputs:
  * two possible dates
  * second date is after the first date (no time travel)
* defensive programming: check if the dates are after 15 Oct 1582 and check if second date is after the first date
* How are inputs represented?
  * six parameters: year1, month1, day1, year2, month2, day2