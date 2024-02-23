## Roles 

- _Development Team_: Cesar, Dylan, Rakesh, Renee, Tim, Tobias 
- _Product Owner_: Cesar,
- _Scrum Master_: Renee

We are thinking of adding more people to the Product Owner, as we interpret it as a more decentralized and dynamic role.

## DoR

A PBI needs to adhere to the SMART principles. See [this](https://www.indeed.com/career-advice/career-development/how-to-write-smart-goals).


- Specific:
  - Before the start of development, we have a clear (agreed upon) definition of what the requirement is about and what should and should not be developed (such that there will be no disagreements later); there should definitely be a clear user story and a use case.
  - User story has the format: As a \<user\> I want to $<$action$>$ in order to \<goal\>, finished by an estimated effort in hours (note that this is the TOTAL effort in hours).
  - Use case has the format from the slides:
    ```
    Use case: <title>
    - Description:
    - Primary Actor:
    - Secondary Actor:
    - Preconditions: 
    - Main flow:
      1. 
      2. 
      3. 
    - Postcondition:
    - Alternative flow:
    ```
- Measurable:
  - Make sure we define a measure such that we can track the progress of the requirement.
- Achievable:
  - Is the user story achievable within its time frame or at all.
- Relevant:
  - Does it sufficiently align with the project requirements?
- Time-based:
  - estimate number of weeks (sprints) needed. eg. $1$ or $2\tfrac12$


## DoD

Before a PBI can be considered as done, it needs to adhere to the following requirements:

- It must be checked if the implemented PBI aligns with the specification.
- Unit Tests need to be present for the implemented feature(s).
- At least two team members need to review the code.
- Implemented features (public functions and classes) need to be documented in the code.