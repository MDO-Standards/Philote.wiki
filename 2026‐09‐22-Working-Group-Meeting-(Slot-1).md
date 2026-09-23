Meeting scheduled for Tuesday, September 22, 2026 1600 EDT, via Teams.


# Attendance

- Christopher Lupp (AFRL)
- Graeme Kennedy (Georgia Tech)
- Roel van de Velde (ESTECO)
- Peter Rohl (General Atomics)
- Nick Orndorff (UC San Diego)
- François Gallard (IRT Saint-Exupéry)
- Joerg Gablonsky (Boeing)
- Sean Wakayama (Boeing)
- Alex Carrere (Boeing)
- Todd DePauw (Boeing)
- AJ Field (NAVAIR, CREATE-AV ADAPT)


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


# Discussion

- Will have a meeting at SciTech. Alex Carrere reserved a room for us to meet in Orlando.
- Need to review unary benchmarks for use cases with large numbers of scalar variables to see if the extra API is worth it.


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