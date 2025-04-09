Meeting scheduled for Wednesday, April 9, 2025 1000 EDT, via Teams. Follow-on meetings will be held every second Wednesday of the month.

# Attendance
- Chris Lupp (AFRL)
- Ranald Engelbeck (Boeing)
- Alex Carrere (Boeing)
- Francois Gallard (IRT Saint Exupéry)
- Anne Gazaix (IRT Saint Exupéry)


# Agenda

- Reintroduction (as necessary)
- Objectives of the Working Group
- Discussion/description of group workflow
- Near term priorities


# Group Workflow

## Proposed Workflow

- Github repository used for code/protocol changes
    - protocol in this repository
    - bindings in their respective repositories
    - changes to code/protocol can be proposed concretely with a Pull Request filed (add Chris Lupp/TBD as a reviewer).
- Questions/free discussion can be held online via the Discussions tab in this (github.com/Philote-MDO/Philote-MDO) repository.
- If you want to propose features/demos, please use the discussions tab (e.g., under Ideas or another applicable subject).
- Working group meetings held via Teams, but documented in the Wiki of this repository.


# Near-Term Priorities

## Identifying Use Cases

- It became clear through some offline discussions, that there are a number of use cases that exist (some that are not captured in the initial paper or initial language bindings.
- There is value in catering to a variety of use cases, not just those of one (or a hand-full) of organizations.
- Capturing these use cases will require sharing of (general) ways analyses are called in Digital Engineering/MDO workflows.


- Kevin Jacobsen (NASA) may have some use cases that would be useful.
   - mphys, aerostructural wing optimization
- relevant industry context (Tony will look into what they can provide)



## Required Features

- Protocol/binding features will mostly be driven by use cases.
- Known needs
    - More robust/general options system (or at least testing the limits of the existing system).
    - User/study ID system to correlate multi-user/varying option use cases.
    - Potential asynchronous API
    - Support of stateless servers (this point will probably require a longer conversation).

## Proposing Benchmarks/Sample Problems

- It may be helpful to provide several benchmark/sample problems, varying in complexity.
- Such problems will aid adoption, but also test existing feature sets and whether they fulfill larger MDO needs.
- Samples should demonstrate interoperability with other frameworks, otherwise this work might imply that this is an OpenMDAO centric effort.


## Documentation

- improve documentation
- behavioral documentation
- "computer science" perspective
- how we fulfill the needs of the MDO community


# Future Work

- involve commercial MDO vendors
- involve analysis tool vendors
- IRT use case presentation?
- expand to multiple protocols (depending on use case requirements)