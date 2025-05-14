Meeting scheduled for Tuesday, May 13, 2025 1600 EDT, via Teams.

# Attendance
- Chris Lupp (AFRL)
- Jason Kao (AFRL


# Agenda

- Renamed group, rename remotes if you have them (git, etc.).
- Collecting use cases
- Collecting requirements


- Francois/Anne presentation in September


# Collecting Use Cases

## From the Americas meeting
- Table:
    - latency "pain limit", percentage of analysis
    - variable (inputs, responses, options) size: scalars, vectors, and if vectors, what is typical in size
    - variable types: floating point/integer/etc.
    - information passing: memory-based/file-based/network-based
    - analysis times
    - metadata: are units provided/required? conversion? other types?
    - what protocols do you use (if any)?
    - do you have geographically distributed use cases?
    - rate how important a standardized interface is to you/your org?
    - would a standard interface help transition tools to your org?
    - what programming language are your analyses written in?
    - what operating systems are your analyses deployed on?
    - what is the most important feature/quantity in this list?

## Additional Considerations

- need to define standard interface
    - interface: a way to interact (bi-directionally) with analysis disciplines that transfers data and triggers behaviors (function, gradient evaluations, etc.). The interface may facilitate instantiation, configuration, execution (linearization, Jacobians, etc.), cacheing, monitoring, etc.
    - standardized interface: a canonical protocol/data abstraction that is compatible across diverse sets of data/disciplines. Ideally, a standardized interface is accepted by a critical mass of engineers and researchers.


- 


# To Do
- Homework: consider what constitutes a (or multiple) relevant use cases for your organization.
- reach out to framework/analysis vendors to participate in working group
- create use case survey
