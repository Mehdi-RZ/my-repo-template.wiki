# [Project_Name] Design Document

## Description
---
* *Description of the product*

* *What is the goal of the product?*



## Constraints and Assumptions 
---
*Any constraint that you need to keep in mind for your design*

*Any assumptions that you have made while coming up with the design*

*Time constraints* :

| Sprints          | Scheduled Releases                | Version  |
| ------------------- | ---------------------- | -------- |
| [ 2 weeks ]              | in [ 4 weeks ] | [MVP] [1.0.0] |

## Potential solutions
---
*Section should include alternative implementations/solutions*

**Document all the Spikes done to evaluate potential solutions.* *

**Should start documenting what was done prior to the spike, what are the specific problems and what kind of solution do we value.* *

**Is it feasible? If the time runs out, “we don’t know yet” is a perfectly acceptable answer to “is it feasible?”. Document what you tried or learned so any other team member could continue if it is decided to resume the spike.* *

**How much effort does it need for each approach? Pro’s and con’s of each approach. The goal of a spike would be to produce knowledge, document results and to reduce uncertainty.* *

**Document what were your alternatives, why you made the decision and how that will affect (positively and potentially negatively) the team and the project.* *

*Knowledge produced and documented as a result of Spike should be enough for the product owner to create the stories to do the real work and help the development team to estimate it.*

link to document pros/cons

## Functional Requirements (Features/epics/user stories)
---

<table>
    <thead>
        <tr>
            <th>Epics</th>
            <th>User Stories</th>
            <th>Details</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>L1 Name : epic 1 title </td>
            <td rowspan=2>L2 Name A : user story 1 title</td>
            <td>L3 Name A + ISSUE #</td>
        </tr>
        <tr>
            <td>L3 Name B + ISSUE #</td>
        </tr>
        <tr>
            <td rowspan=2>L2 Name B</td>
            <td>L3 Name C + ISSUE #</td>
        </tr>
        <tr>
            <td>L3 Name D + ISSUE #</td>
        </tr>
    </tbody>
</table>

## System Design and Architecture
---
>  [Draw.io](https://app.diagrams.net/).  
### *Tech stack*
The list of technologies we will use to build the application are as follows ( Backend/Frontend/APIs/libraries/...) :

| Technology          | Purpose                | Version  |
| ------------------- | ---------------------- | -------- |
| [Java]              | [Programming Language] | [11.0.9] |
| [Postgres]          | [Database]             | [13.1]   |
| [Backend Framework] | [Spring Boot]          | [2.4.1]  |
| [Frontend]          | [React]                | [17.0.1] |

### *Software Design*
*Architecture* :

    We plan to build the application using [Architecture] style. 
*System Design*

    * insert system design diagram *
### *Use case Diagram*

    * insert Use case diagram *
### *Activity Diagram*

    * insert Activity diagram *
### *Data Model*

    * insert Data Model diagram *
### *Algorithms and logic*

    * link to wiki *
### *User Interface Design*

    * insert FrontEnd Design *




## Non-functional Requirements

Non-functional requirement for the project are:

| Quality Attribute | Description                                                  | Target                                                       |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Performance]     | [Transaction Response Time]                                  | [2 seconds]                                                  |
| [Availability]    | [System Uptime]                                              | [99.9]                                                       |
| [Throughput]      | [Number of requests/transactions per second at peak time]    | [1000 RPS]                                                   |
| [Auditability]    | [Ability of the application to show what has happened to it, who did it and when] | [A log file that captures the event with the timestamp]      |
| [Reliability]     | [Mean time to recovery]                                      | [System should be able to recover from failure under 5 mins] |
| [Usability]       | [Usability can be described as the capacity of a system to provide a condition for its users to perform the tasks safely, effectively, and efficiently while enjoying the experience] | [Browsers: Chrome, IE, Firefox] <br />[Screen Size]          |
