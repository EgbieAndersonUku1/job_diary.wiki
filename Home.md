
# Job Diary - Keeps track off your jobs so you don't have to

![The online diary to keep track of your jobs](http://www.jobpayraise.com/wp-content/uploads/2009/10/Diary-300x280.jpg)


# Welcome to the job_diary wiki!

## Why did I create job diary and why not use Excel to track your jobs?

The primary reason I created this web application was to keep track of the different locations for the places that I have worked as well as the different rate of pay associated with each place. 

Yes it is true that Excel is a great application and can be used for storing data especially in the format that I require. But the problem that led me to create this application was because over a certain period amount of time I have worked in a lot of different places which has resulted in a spreadsheet that is hundred of hundreds rows long. This has made it exceptional difficult to query jobs based on their location, job title, hours, pay, etc.

## What is job diary?

Job diary is a web application that can be run on your personal computer or laptop to keep track of the different jobs that you have worked, currently working or not yet worked. It can be used by people who work shifts, non-shifts, 9-5, etc. 

Once logged in the web application's home page is divided into four parts .
* Search page
* Entry page
* History page
* Active page. 

The **search page** enables the user to search for jobs that are either active or non-active based on their location, job title, pay, hours, months, range between two months, etc.

The **entry page** enables you to add jobs to the database more specifically the job attributes such as the job title, the job location, the job description, the hours worked, the hourly rate, etc.

The **history page** shows you all jobs that you have worked in the past.

The **Active page** shows you all future jobs that you have yet to work.

## I know this is a stupid question but how do I use the search form?

The search form contains twelve fields. The first ten fields enables the user to search the database based the attribute of the jobs e.g. job title, location, etc. The bottom field enables the user to search for job based on the range of two dates. This can either been in _months_ or _dates_ but not a combination of both. For example you cannot use month in the first field and date in the second field or vice versa as this will result in the application returning a not found on the data even though the data might exist. The values for both fields must be the same type. If months are used for both fields the application will return all the days worked between those two months including the starting and ending months. If dates are used instead which must be in the form of _YYYY-MM-DD_ the application returns all the days worked between those two dates including the starting and ending date.