# Context
NLnet foundation has the project data available in a Triple store. This store can be queried using SPARQL. Therefore learning SPARQL may help us be more productive and allow ongoing access to the latest, current information about the projects.

Note: NLnet foundation manages access to the Triple store we need them to provide us with appropriate access.

# Installation
## Local installation of the Apache Jena tools including their SPARQL command-line tool.

* https://adoptium.net/en-GB/temurin/archive/?version=17 Java Version 17 LTS (as used by the Apache tools) 
* https://jena.apache.org/documentation/tools/ Install the command line tools

How to know the installation works? run `sparql --version` as per the Jena docs.

## Local installation of Apache Jena Fuseki
Please see Apache Jena's documentation. 

Or on MacOS it can be installed using homebrew https://formulae.brew.sh/formula/fuseki and run e.g. with a test RDF file from the Apache project site:

`/opt/homebrew/opt/fuseki/bin/fuseki-server --file vc-db-1.rdf /name`

and then accessed using `localhost`:

`http://localhost:3030/#/dataset/name/query`

More examples are available in https://jena.apache.org/documentation/fuseki2/fuseki-quick-start.html

# Online
Apache Jena Fuseki provides a web-based query interface. NLnet have a hosted instance, details are available of how to access this for contributors to this repo.

# Related work
* SPDX https://spdx.org/ seems to focus on licenses and security vulnerabilities. It has some information related to the software in a codebase https://github.com/spdx/spdx-3-model/tree/main/model/Software/Properties but too abstract for our purposes
* In case we want to obtain licensing information from code repos, FSFE has software to do so: https://reuse.software/ and the source code: https://git.fsfe.org/reuse 