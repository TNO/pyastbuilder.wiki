# Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

## Prerequisites

You need to install the following software:
* python 
    * v3.3 (or higher); 
    * v2.7 (or higher) ["wide builds"](https://www.python.org/dev/peps/pep-0261/) for full Unicode support.
* [pyparsing](http://pyparsing.wikispaces.com/)
* [rfc3987](https://pypi.python.org/pypi/rfc3987)

## Installing

Use of `pyastbuilder` is based on python code integration, i.e., use of the libraries that `pyastbuilder` provides. Installation is (to be) supported in two distinct ways: either by cloning the sources from Git and make them available to your code base, or installing the code with `pip`. 
Both ways result in the same setup: having the sources available in your python path.

### Setup by Git

1. Just clone this project in your local directory, i.e.,
```
$ cd /path/to/my/git/directory
$ git clone https://github.com/TNO/pyastbuilder.git
```

2. Make it available on your python path 
```
Example to be included
```

### Setup by `pip`

This method *YET TO BE PROVIDED*

## Testing your installation
Here's a demo of what `pyastbuilder` can do once it has been set up. We use the `sparqlparser` for that.

First, create a python source file; you can call it `sparqltest.py` and paste the following python code:

```python
from parsertools.parsers.sparqlparser import parseQuery

# Parsing a complete query
# For this, only the import parseQuery is needed

# Define a valid sparql SELECT-query
querystring = '''
ASK { 
    SELECT * {}
    } 
'''

# Parse the query string
query = parseQuery(querystring)

# Show its AST
print(query.dump())
```

Now, run the python script you've just created:
```
$ python sparqltest.py
```

If your installation was correct, it will produce the following output (or very similar to it):
```
parsertools version 0.2.6, build 2676
[QueryUnit] /ASK { SELECT * { } }/
|  [Query] /ASK { SELECT * { } }/
|  |  > prologue:
|  |  [Prologue] //
|  |  [AskQuery] /ASK { SELECT * { } }/
|  |  |  [ASK] /ASK/
|  |  |  |  ASK
|  |  |  > where:
|  |  |  [WhereClause] /{ SELECT * { } }/
|  |  |  |  [GroupGraphPattern] /{ SELECT * { } }/
|  |  |  |  |  [LCURL] /{/
|  |  |  |  |  |  {
|  |  |  |  |  > pattern:
|  |  |  |  |  [SubSelect] /SELECT * { }/
|  |  |  |  |  |  [SelectClause] /SELECT */
|  |  |  |  |  |  |  [SELECT] /SELECT/
|  |  |  |  |  |  |  |  SELECT
|  |  |  |  |  |  |  [ALL_VALUES] /*/
|  |  |  |  |  |  |  |  *
|  |  |  |  |  |  > where:
|  |  |  |  |  |  [WhereClause] /{ }/
|  |  |  |  |  |  |  [GroupGraphPattern] /{ }/
|  |  |  |  |  |  |  |  [LCURL] /{/
|  |  |  |  |  |  |  |  |  {
|  |  |  |  |  |  |  |  > pattern:
|  |  |  |  |  |  |  |  [GroupGraphPatternSub] //
|  |  |  |  |  |  |  |  [RCURL] /}/
|  |  |  |  |  |  |  |  |  }
|  |  |  |  |  |  [SolutionModifier] //
|  |  |  |  |  |  [ValuesClause] //
|  |  |  |  |  [RCURL] /}/
|  |  |  |  |  |  }
|  |  |  [SolutionModifier] //
|  |  [ValuesClause] //
```
The first line identifies the version and build of the tool. The rest of the output presents the parsed AST. Indeed, dumping an AST results in a rather verbose tree, but you will find it very useful as reference when building your particular code. 

## More Information

For developers of this project, you can find the *API Documentation* as README.md files in every folder of the source tree. For users of the project, i.e., developers that want to integrate this project into their own python sources, this wiki provides you with documentation on how to achieve this.

