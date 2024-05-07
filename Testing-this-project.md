# Context
This project is not immune from testing! However, not all tests need to be written using a unit testing framework and tests may include structured data. 

## Structured data
Structured data may include files with content, e.g. a csv or tsv file, and/or hard-coded data structures written in python code, e.g. to construct a known pandas dataframe in python code.

## File-based testing
This project inherently reads and writes files. We've already encountered problems when we've updated the data structure and/or contents of intermediate files e.g. that tracks the progress of the various git URLs. While we could restructure the code so that the file contents could be mocked I don't think that's the most appropriate approach as it may make the codebase more complicated than it would otherwise need to be. Instead let's provide and use files for testing where the contents of these files help exercise the desired behaviour of the scripts in this project.

These files may have relatively few entries compared to the full list of NLnet projects to minimise unnecessary processing and unnecessary storage.

We've not yet worked out (determined) how to verify the results of processing these test files. Initially the checks may be done interactively by the development team. We may be able to use ideas first implemented in https://github.com/ISNIT0/AndroidLogAssert and some of the notes in https://github.com/ISNIT0/log-searcher may help us to decide what outputs the scripts should generate in order to help a) debug issues from a user/usage perspective and b) verify the code's working as intended from a technical perspective.