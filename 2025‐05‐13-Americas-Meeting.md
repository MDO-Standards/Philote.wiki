Meeting scheduled for Tuesday, April 8, 2025 1600 EDT, via Teams. Follow on meetings will be held every second Tuesday of the month.

# Attendance
- Chris Lupp (AFRL)
- Peter Rohl (General Atomics)
- Tony De La Garza (Lockheed Martin)
- Darcy Allison (Anduril)
- Sean Wakayama (Boeing)
- Kentaro Sugiyama (Northrop Grumman)
- Madeline Miller (UDRI/AFRL/CREATE-AV ADAPT)
- Joerg Gablonsky (Boeing)
- Eliot Arestin-Hariton (NASA)
- Juan Montorro (Lockheed Martin)


# Agenda

- Reintroduction (as necessary)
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

- aerostructural wing
- small, notional UAS to demonstrate DOE, optimization


# Future Meetings
- Joerg Gablonsky presentation on NASA contract, MDO tools (standard evaluator) (June)
- ESAVE (non-ITAR, past SciTech) Northrop and Lockheed
- EXPEDITE (non-ITAR, past SciTech) Lockheed