# Recurring Events

As with most things date and time related handling recurring events is tricky.

## The Problem

We want to allow users to create events that repeat (daily, weekly, monthly,
yearly, etc.) an indefinite number of times or until a specific date.

## A Solution

Now we obviously can't store info for every possible occurrence of the event
from now to eternity, but we can store the formula for calculating those
occurrences.

An Example:

Alice signs up for Netflix in January 2019 which creates a monthly billing
event. That event will be stored in an `events` table along with a formula for
calculating when subsequent events occur.

Alice views her expenses for May 2019. She does not have any non-recurring
events for May, but she still has that recurring Netflix event/bill from January.
In order to display the event for May we must first get all recurring events
from Alice's account. Then for each event we use the saved formula to calculate whether to
show the event for May 2019 or not.

## The Details

Thankfully there is already a standard way to calculate the formula we need.

Enter the [iCalendar spec](https://icalendar.org/RFC-Specifications/iCalendar-RFC-5545/)
and more specifically the [Recurrence Rule](https://icalendar.org/iCalendar-RFC-5545/3-3-10-recurrence-rule.html)

To make a (very) long story short there is a standard way of representing a
recurring event; it is called an `RRule`. This is the formula we need to store
in our database, and [this](https://github.com/jakubroztocil/rrule) is the
library we are going to use interact with those formulas.

## What about using the database to do the date calculations?

It would definitely be more convenient if we could set this up in the database,
but standard PostgreSQL does not provide a way to do this. If we had direct
access to our database server we could add [this extension](https://github.com/petropavel13/pg_rrule),
but we don't have direct access. Also I'm not sure it's a great idea anyway as
our app would now rely on a custom configuration of PostgreSQL and would be
less portable.

## Additional Info

- [RRule Generator](https://icalendar.org/rrule-tool.html)
- [Again and Again! Managing Recurring Events In a Data Model](https://www.vertabelo.com/blog/technical-articles/again-and-again-managing-recurring-events-in-a-data-model)
- [The deceptively complex world of calendar events and RRULEs](https://www.nylas.com/blog/calendar-events-rrules/)
