Meeting scheduled for Tuesday, September 22, 2026 1600 EDT, via Teams.


# Attendance

- Christopher Lupp (AFRL)
- François Gallard (IRT Saint-Exupéry)
- Alex Carrere (Boeing)
- Tony De La Garza (Lockheed Martin)


# Agenda

- Action items from last time
    - GEMSEO plugin repo (IRT)
    - Close and evaluate poll data
       - still need to complete this.
    - Extend Philote API
        - file passing
           - J.-C. Giret and C. Lupp met to discuss/propose implementation and plan development
           - Job ID/job system to be merged first
        - job IDs, etc.
           - Current PR (reviewed by J.-C.G., waiting on changes/updates by C.L.
        - non-streaming calls
           - implemented a unary api
           - benchmarked unary api
           - overhead of additional API may not be worth it
        - stateless api
           - tbd
           - discussed stateless work with J.-C.G. and we think it may lead to much more complicated architectures and loss of computational efficiency/current stateful efficiency
    - DAKOTA reach-out (Joerg)
        - need to follow up further (C.L.)


# Discussion (Tuesday)

- Will have a meeting at SciTech. Alex Carrere reserved a room for us to meet in Orlando.
- Need to review unary benchmarks for use cases with large numbers of scalar variables to see if the extra API is worth it.

# Discussion

- We need to create community/contribution guidelines
    - It should be clear how people outside the working group can contribute and what expectations are put forward for contributors.
    - Maybe we should start from an existing community project and modify to our needs. E.g., CouchDB
    - Should include code of conduct so that we can warn/ban violators
- Will start a shared document to draft a JOSS article.
- Do we have a plan for interfacing with agentic systems?
    - May need to revisit this topic another time. The approach is fundamentally compatable with agentic workflows, but this is a deeper conversation than just the interface.


# To Do

- file passing meeting
- DAKOTA
- Standard Evaluator/Philote interface (Joerg is working on it)
   - Excel interface
   - SMT surrogates interface
- ESTECO/XFoil integration with Philote


# Backlog (but planned)

- TACS example coordinating with GA Tech
- Zephyr VLM example
- Perseus (geometrically nonlinear aeroelastic framework) example