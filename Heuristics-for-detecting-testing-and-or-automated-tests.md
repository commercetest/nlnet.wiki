# Context
There are several indicators that projects a) perform testing and/or b) have automated tests. Here are some initial heuristics that may help indicate if either or both of these apply. The heuristics may want tailoring to suit the programming languages, testing frameworks, and norms of test automation code.

Again initially, we'll assume the written language is probably English and that any folder, test, etc. naming will be based on English terms such as 'test', 'testing', and so on.

Approximately 60% of the projects are hosted on github.com and approximately 10% are hosted on gitlab.com. These may present query mechanisms such as APIs, GraphQL templates, URL parameters, and so on that'd facilitate various searches for tests and/or information about testing. As we expand the analysis to other code hosting domains please document the query mechanisms for each code hosting domain.

Please also add information to this wiki page as and when new heuristics are identified/discovered e.g. for programming languages we hadn't previously included in our analysis.

# Heuristics
Heuristics are fallible indicators a project _may_ include testing and/or tests. There do not guarantee they do. Nor do they confirm the tests are actually run regularly; nor do they indicate the tests pass, or that the tests are actually providing useful information. 

1. Folders, files, and methods that include the word `test`.
1. Importing a testing framework such as TestNG or junit in Java projects.
1. Issues that contain the words 'test', 'tests', or 'testing'.

# Files to exclude?
At least one of the projects, [github.com/oilshell/oil](https://github.com/oilshell/oil), appears to include a copy of python 2.7.13 which includes its own set of tests. Currently these are counted as being part of that project's repo when we query using the github apis. Should these be excluded, and if so how might we detect their existence automatically in codebases?