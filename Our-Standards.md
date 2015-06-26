[[Home]] ▸ [[Team Design Process]] ▸ **Our Standards**

### Definition of Done

Prior to marking a user story as done, the user story is:
* coded including unit tests
* peer-reviewed
* checked into our dev branch
* evaluated against suite of automated tests
* deployed
* functionally tested
* vetted with our product owner

Additional considerations are applied to each user story, including code quality, security, accessibility, performance and scalability. 

### Code Quality

During peer-reviews we focus on code quality to ensure the code is:
* Clear
* Organized
* Sufficiently covered by effective automated tests
* Written with clear and meaningful naming conventions
* Accurate
* Free of CodeNarc violations
* Not duplicative
* Refactored where necessary

### Security

We review security for all pages to ensure we have defended against cross-site scripting (XSS) and cross-site request forgery (CSRF) attacks. 

### Accessibility 
Pages are evaluated for accessibility to ensure that the following use cases pass:
* I need to be able to execute product functions from a keyboard on software where the function itself or the result of performing a function can be discerned textually.
* I need to be able to have on-screen focus on all UI elements that can be accessed by the keyboard. 
* I need to have an indicator of the current focus on the UI that also moves among interactive UI elements as the input focus changes.
* The application needs to have the on-screen focus programmatically exposed so that my AT can track focus and focus changes.
* I need at least one mode of operation and information retrieval that does not require vision. I need the system to support the use of assistive technology that is used by blind or visually impaired users.
* The application needs to have appropriate names, alt text, table summaries, and labels that are programmatically linked to the correct user interface elements.