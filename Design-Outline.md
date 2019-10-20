# Design Outline

This is an outline for what we need for the design of the website, in order to
better assist our designer Caleb with designing with website.

## General Info

We'll be using [Material Design](https://material.io/design/), as it's a simple
standard that also has a lot of frontend library components for React
implemented for it already. While we're using this standards

## References

A list of reference websites. Doesn't necessarily have to be a scheduler
website, mainly for the overall look and feel for it. Will also include the
prototypes that we make.

## Main Webpage

The main webpage will need(rougly):

- Course Search
  - Search for a *course*, such as given "CSCE" and "12", would show "CSCE 121",
  and show like its title(and maybe the amount of sections it has)
  - Selecting a course here would add it to the list of selected courses
- Section Search
  - Given a course, show all of the sections that it has, with each including:
    - Meeting Times
      - May be multiple(lecture & lab), and may be at different buildings
    - Instructor
      - Average grade distribution for previous semesters? Averaged
    - Currently enrolled students/available seats, max seats/enrollment
    - Credit hours?
  - Similar to what Aggie Scheduler has
- Displaying schedules
  - Need some way to display *multiple* schedules.
    - Either have some list of multiple schedules, or perhaps have a "tabbing"
    mechanism with different schedules in each?
  - Also might need a way to have like one "main" schedule
- Some place to generate/show CRN's for all of the classes, so you can plug them
directly into Howdy.
- A place to log in with Google
- Currently selected courses to be searching for
- A place for locked in sections that you know you want(that the schedule
generator will use to find schedules that fit around them).
