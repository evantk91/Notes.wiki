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

## Understand the output
Return a number giving the number of days between the first date and the second date

## Solving the problem: Work out examples
* daysBetweenDates(2012, 12, 7, 2012, 12, 7) => 0
* daysBetweenDates(2012, 12, 7, 2012, 12, 8) => 1
* daysBetweenDates(2012, 12, 8, 2012, 12, 7) => undefined
* daysBetweenDates(2012, 6, 29, 2013, 6, 29) => 365
* daysBetweenDates(2012, 6, 29, 2013, 6, 31) => undefined

## Solving the problem: work out by hand
* Try: daysBetweenDates(2013, 1, 24, 2013, 6, 29)
  * January 2013 => 7 
  * February 2013 => 28
  * March 2013 => 31
  * April 2013 => 30
  * May 2013 => 31
  * June 2013 => 29
  * **Total: 156**

* Try: daysBetweenDates(2012, 12, 7, 2024, 6, 29)
  * 2014 => 365
  * 2015 => 365
  * 2016 => 366
  * ...

## Solving the problem: pseudocode
```
days = # of days in month1 - day1
month1 += 1
while month1 < month2:
  days += # of days in month1
  month1 += 1
days += day2
while year1 < year2:
  days += days in year1
```
* this does not handle input dates in the same month, month2 < month1, counting days in leap years

## Solving the problem: different approach
```
days = 0
while date1 is before date2:
    date1 = advance to next day
    days += 1
```
* Develop a simple mechanical solution
* Don't optimize prematurely
* lets define a nextDay function to determine the next date:
```
def nextDay(year, month, day):
   if day < 30:
      return year, month, day + 1
   else:
      if month < 12:
         return year, month + 1, 1
      else:
         return year + 1, 1, 1
```
* we are making progress!
  * write small bits of code and test them
  * know what they do

* Lets define daysBetweenDates using nextDay. Lets do this before refining nextDay
```
def dateIsBefore(year1, month1, day1, year2, month2, day2):
   if year1 < year2:
      return true
   if year1 == year2:
      if month1 < month2:
         return True
      if month1 == month2:
         return day1 < day2
   return False

def daysBetweenDates(year1, month1, day1, year2, month2, day2):
   days = 0
   while dateIsBefore(year1, month1, day1, year2, month2, day2):
      year1, month1, day1 = nextDay(year1, month1, day1)
      days += 1
   return days
```
* Program defensively: what do we do if an input is invalid? What should happen if date 1 is not before date 2?
* Lets add an assertion to the code to catch invalid inputs:
```
def daysBetweenDates(year1, month1, day1, year2, month2, day2):
   assert not dateIsBefore(year2, month2, day2, year1, month1, day1)
   days = 0
   while dateIsBefore(year1, month1, day1, year2, month2, day2):
      year1, month1, day1 = nextDay(year1, month1, day1)
      days += 1
   return days
```
* This allows for the case when the dates are equal, but excludes all cases when date 2 is before date 1

## Dealing with Real World Complexity
* we need to add the real world complexity that all months dont have the same number of days
* we solved the majority of the problem and now need to address this
* we start with a stub daysInMonth function that returns 30 days for all months
```
def daysInMonth(year, month)
   return 30

def nextDay(year, month, day):
   if day < daysInMonth(year, month):
      return year, month, day + 1
   else:
      if month < 12:
         return year, month + 1, 1
      else:
         return year + 1, 1, 1
```
* write test cases to test the functions:
```
def test():
   assert daysBetweenDates(2013, 1, 1, 2013, 1, 1) == 0
   assert daysBetweenDates(2013, 1, 1, 2013, 1, 2) == 1
   assert nextDay(2013, 1, 1) == (2013, 1, 2)
   assert nextDay(2013, 4, 30) == (2013, 5, 1)
   assert nextDay(2012, 12, 31) == (2013, 1, 1)
   print "Test finished"
```
* lets modify the daysInMonth for all months except for February
```
def daysInMonth(year, month):
   if month in (1, 3, 5, 8, 10, 12):
      return 31
   else:
      if month == 2:
         return 28
      return 30
```
* we can add additional tests
```
def test():
   assert daysBetweenDates(2013, 1, 1, 2013, 1, 1) == 0
   assert daysBetweenDates(2013, 1, 1, 2013, 1, 2) == 1
   assert nextDay(2013, 1, 1) == (2013, 1, 2)
   assert nextDay(2013, 4, 30) == (2013, 5, 1)
   assert nextDay(2012, 12, 31) == (2013, 1, 1)
   assert nextDay(2013, 2, 28) == (2013, 3, 1)
   assert nextDay(2013, 9, 30) == (2013, 10, 1)
   assert daysBetweenDates(2013, 1, 1, 2014, 1, 1) == 365
   print "Test finished"
```
* we now write a function to determine if a year is a leap year
```
def isLeapYear(year):
   if year % 400 == 0:
      return True
   if year % 100 == 0:
      return False
   if year % 4 == 0:
      return True
   return False

def daysInMonth(year, month):
   if month in (1, 3, 5, 8, 10, 12):
      return 31
   else:
      if month == 2:
         if isLeapYear(year):
             return 29
         else:
             return 28
      return 30
```
* we can add additional tests
```
def test():
   assert daysBetweenDates(2013, 1, 1, 2013, 1, 1) == 0
   assert daysBetweenDates(2013, 1, 1, 2013, 1, 2) == 1
   assert nextDay(2013, 1, 1) == (2013, 1, 2)
   assert nextDay(2013, 4, 30) == (2013, 5, 1)
   assert nextDay(2012, 12, 31) == (2013, 1, 1)
   assert nextDay(2013, 2, 28) == (2013, 3, 1)
   assert nextDay(2013, 9, 30) == (2013, 10, 1)
   assert nextDay(2012, 2, 28) == (2012, 2, 29)
   assert daysBetweenDates(2012, 1, 1, 2013, 1, 1) == 366  
   assert daysBetweenDates(2013, 1, 1, 2014, 1, 1) == 365
   print "Test finished"
```
## Conclusion
* Problem Solving Steps:
  * Dont Panic!
  * What are the inputs?
  * What are the outputs?
  * Work through some examples by hand
  * Simple mechanical solution
  * Develop a solution incrementally and test as we go (thin vertical slices)