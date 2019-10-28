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
On our main page, we need to have:
- Course & Section search
  - Course Search
    - Differentiate honors sections somehow (H after class name?)
    - Or have a check box to show honors sections only
  - Section("I want a particular section")
    - Be able to select all courses of an instructor
    - Show/hide full sections
    - Settings Dialog
      - Select Web only, Honors only, etc
    - Select out a pool of courses that you potentially want
    - Individual Sections
      - Meeting times
        - May be multiple(lecture & lab), and may be at different buildings
      - Instructor w/ past GPA distributions
- Displaying schedules
  - Store schedule that you may want for later
  - Show a list of schedules that were generated (possibly using tabs, or a vertical-scrollable list)
    - Give a summary of each generated schedule
  - Also have a basic/non-graphic view
- Some place to generate/show CRN's for all of the classes, so you can plug them directly into Howdy.
- A place to log in with Google
- Currently selected courses to be searching for
- A place to lock in sections that you know you want (that the schedule generator will use to find schedules that fit around them).
