## Daily Stand Ups 9am, 12pm, 3pm
* What did you accomplish in the past 3 hours?
* What will you finish in the next 3 hours?
* What is blocking you? Can anyone help?

## 5 Key Principles 
1. Put the needs of the **user** first
2. Release early, iteratively, and **often**
3. Don't slow down **delivery**
4. Only do it if it adds **value**
5. Work in the **open**

## Goals by Day 
* **Wednesday 6/17**- Getting Ready and Prep
* **Thursday 6/18**- Settling on our Idea
* **Friday 6/19**- Building a Backlog
* **Monday 6/22**- Development begins, Draft Results page design, Build the MVP (minimal viable product) 
* **Tuesday 6/23**- Finish the MVP
* **Wednesday 6/24 - Thursday 6/25**- Implement Extra Features and Harden Final Product
* **Friday 6/26**- DELIVER THE PRODUCT!

#How We Communicate

1. Our primary means for team based chat communication is [Slack](https://slack.com/).
  * We have a separate chat channels for each major aspect of our technical proposal process. Example Design team posts in the UX Design channel and Technical aspects of the data is in the FDA-Technical channel.

2. Development Kanban through [waffle.io](https://waffle.io/). These are our 
  1. **Backlog**- Just an idea that is assigned a value and an estimated size of resources needed to be implemented.
  2. **In Design**- Working on a design for the idea. 
  3. **Ready for Development**- The idea has been turned into a design and is ready to be assigned for development.
  4. **In Development**- Design has been assigned to a developer or development team and is being implemented with Unit Tests
  5. **Ready for Test**- Implementation is done, Unit Tests have all pass, CodeNarc passed, peer reviewed, DOD complete, ready for Functional and Automated Tests. 
  6. **In Test**- User Stories are being checked, writing Automated and Functional tests, check the NFR.
  7. **Ready for Deploy**- All tests pass and ready for production deploy. 
  8. **Done**- Product owner has accepted, has been merged into master, and has been deployed to production.

## Definition of Done

Prior to marking a user story as done, the user story is:
* coded including unit tests
* peer-reviewed
* checked into our dev branch
* evaluated against suite of automated tests
* deployed
* functionally tested
* vetted with our product owner

Additional considerations are applied to each user story, including code quality, security, accessibility, performance and scalability. 

**Code Quality:**
During peer-reviews we focus on code quality to ensure the code is:
* Clear
* Organized
* Sufficiently covered by effective automated tests
* Written with clear and meaningful naming conventions
* Accurate
* Free of CodeNarc violations
* Not duplicative
* Refactored where necessary

**Security:**
We review security for all pages to ensure we have defended against XSS and CSRF. 

**Accessibility:**
Pages are evaluated for accessibility to ensure that the following use cases pass:
* I need to be able to execute product functions from a keyboard on software where the function itself or the result of performing a function can be discerned textually.
* I need to be able to have on-screen focus on all UI elements that can be accessed by the keyboard. 
* I need to have an indicator of the current focus on the UI that also moves among interactive UI elements as the input focus changes.
* The application needs to have the on-screen focus programmatically exposed so that my AT can track focus and focus changes.
* I need at least one mode of operation and information retrieval that does not require vision. I need the system to support the use of assistive technology that is used by blind or visually impaired users.
* The application needs to have appropriate names, alt text, table summaries, and labels that are programmatically linked to the correct user interface elements.

