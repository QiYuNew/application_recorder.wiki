# Welcome to the User Manual for Job Application Recorder!
### This is an Excel-based form with convenient input interface.
## [Download Now](../blob/master/book1.xlsm)

### - If you want to know how to use it, please just go through the User Manual.
- [User Manual](#user-manual)
- [Under the hood](#under-the-hood)
---
## User Manual
**0. Please Enable Macros When the Message Bar Appears**
- [Optional Settings](https://support.microsoft.com/en-us/office/enable-or-disable-macros-in-office-files-12b036fd-d140-4e74-b45e-16fed1a7e5c6)

**1. There are 2 Sheets**

- To check all the records, please go to Sheet1.

- To insert a new record, please go to Sheet2.

**2. Insert a new record**
- There are 5 fields, the only one you should focus on is the first one.
- I recommend using the company name concatenate to the position title for the first field. Like "apple-software developer".
- The "method" field is a drop-down menu. You can choose the way of applying for a job.
- You don't need to change the "date" field, the date will be generated automatically. The format for "date" is text/string, feel free to paste your old records. There is no date-converting issue.
- The "password" & "note" fields are optional.

<img src="images/1.png" width="47.5%"><img src="images/2.png" width="50%">


**3. You can find all the records in Sheet1**
- Please use the built-in sort function to sort your records. You can sort by "companyName+positionTitle" in ascending order or "date" in descending order.
- Be aware of selecting all the columns to prevent data inconsistency.
![3](images/3.png)


**4. The script I wrote will check for possible duplicate "companyName+positionTitle" and pop up a warning.**
- No: ignore the duplicate, insert a new record.
- Cancel: insert nothing.
- Yes: update the rest of the four fields.
![4](images/4.png)
---
## Under the hood
**1. The formats of the 5 input fields in Sheet2**
- "date" is Text
- the rest of the fields are General

**2. Click "Developer Tab" and choose "Visual Basic", you will see the script.**
- Please check the Microsoft Docs to enable the Developer Tab.
- If you have any questions, please email qiyunewATgmail.com.
![5](images/5.png)
