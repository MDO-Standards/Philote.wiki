Meeting scheduled for Wednesday, April 8, 2026 1600 EDT, via Teams.


# Attendance

- Chris Lupp (AFRL)
- Hollis Smith (AFRL)
- Darshan Sarojini (Virginia Tech)
- Jean-Christophe Giret (IRT Saint-Exupéry)
- François Gallard (IRT Saint-Exupéry)
- Alex Carrere (Boeing)
- Tony De La Garza (Lockheed Martin)
- Todd DePauw (Boeing)


# Agenda

- SciTech meeting recap
- MDO Interface poll went out during SciTech. Please fill it out, if you have not done so yet. We intend to close the poll this week.
- Interface examples
    - Created an XFoil Discipline that calls the xfoil executable, handling information passing between Philote via file io.
    - Create an interface (Python) to OpenAeroStruct with a simple example.
- MDO TC Teams instance. Can I send everyone's contact info to Ana to have you added to the MDO Teams?


# Discussion (Tuesday, Slot 1)

- What about adding a DAKOTA example to help guide COTS development?
- Reach out to DAKOTA team about inclusion in working group? (Joerg will reach out to contacts)
- Example in modeFRONTIER?
- TACS example coordinating with GA Tech
- We may want to add a batch processing mode to reduce network latency for DOEs etc (e.g., surrogates)

# Discussion

- IRT has created a GEMSEO plugin for Philote and could share it along with examples
- IRT is interested in how the OAS example works and increasing documentation about the OpenMDAO subproblem wrapper to help devs wrap their own subproblems
- J.C. Giret offered to collaborate on the development of the file transfer API design -> will collaborate via Github Issues/Discussion


# To Do

- Close and evaluate poll data (Chris)
- Push examples to PyPI
- Update documentation
   - add references to PyPI for the python package/docs
- Extend Philote API
    - file passing
    - job IDs, etc.
    - non-streaming calls
    - stateless api
