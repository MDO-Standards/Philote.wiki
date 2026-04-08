Meeting scheduled for Tuesday, April 9, 2026 1600 EDT, via Teams.

# Attendance

- Chris Lupp (AFRL)
- Graeme Kennedy (Georgia Tech)
- Roel Van De Velde (ESTECO)
- Alexander Duggan (ESTECO)
- Sean Wakayama (Boeing)
- Joerg Gablonsky (Boeing)
- Jason Krist (Siemens)
- Peter Rohl (General Atomics)


# Agenda

- SciTech meeting recap
- MDO Interface poll went out during SciTech. Please fill it out, if you have not done so yet. We intend to close the poll this week.
- Interface examples
    - Created an XFoil Discipline that calls the xfoil executable, handling information passing between Philote via file io.
    - Create an interface (Python) to OpenAeroStruct with a simple example.
- MDO TC Teams instance. Can I send everyone's contact info to Ana to have you added to the MDO Teams?


# Discussion

- What about adding a DAKOTA example to help guide COTS development?
- Reach out to DAKOTA team about inclusion in working group? (Joerg will reach out to contacts)
- Example in modeFRONTIER?
- TACS example coordinating with GA Tech
- We may want to add a batch processing mode to reduce network latency for DOEs etc (e.g., surrogates)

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
