# Scraper Models

## Course

- Department
  - CSCE
- Course number
  - 221
- Title
  - I.e. Data Structures & Algorithms
- Description?
  - The description of the course, such as for CSCE 221:
    - Data Structures and Algorithms. (3-2). Credit 4. Specification and implementation of basic abstract data types and their associated algorithms including stacks, queues, lists, sorting and selection, searching, graphs, and hashing; performance tradeoffs of different implementations and asymptotic analysis of running time and memory usage; includes the execution of student programs written in C++. Prerequisite: CSCE 113 or CSCE 121. Corequisite: CSCE 222.
- Table Name: “courses”

## Section:

- Subject/Department
  - CSCE
- Course Number
  - 121
- Section number
  - 501
- Term Code
  - I.e. 201931 - The term code for Fall 2019 at College Station
- Min credits
  - Minimum/normal credit hours
- Max credits
  - Can be null
- Max enrollment/seats
  - Max amount of seats/students that can be in the Section
- Current enrolled
  - Current amount of students in the section
- Instructor
  - The Instructor’s according ID, such as T01614575 for Aakash Tyagi
- Meetings
  - Collection of Meetings, such as for a section having a lab and a lecture
- Table name: “sections”

## Meeting

- Probably is going to be in the same file as the Section
- Crn
- Building
  - Can be up to 5 characters long(JCAIN)
- Meeting days
- Start time
- End time
- Meeting Type
  - Lecture(LECT), Lab, recitation(RECT)
- Table name: “meetings”

## Instructor

- Id?
  - Such as T01614575 for Aakash Tyagi
- Name
- Pidm
  - Another form of their id, such as `2035710`
- Email
- Table name: “instructors”

## Department

- Code
  - CSCE, equivalent to subject code
- Description
  - Department Description, i.e. `CSCE - Computer Sci & Engr`
- Table name: “departments”
