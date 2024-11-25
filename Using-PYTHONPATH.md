# Context
This codebase includes various utility functions. Your Python runtime environment may find these automatically. If not, the main programs may fail to find these utilities and therefore refuse to continue.

# Workaround
Use the environment variable `PYTHONPATH` to add the root folder of this codebase to your terminal environment. The following command does this assuming it is run in the root folder.

````
export PYTHONPATH=$PYTHONPATH:`pwd`
````