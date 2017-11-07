# Structure of the tests

Since `pyastbuilder` provides for a class structure API of the AST of a particular language, testing needs to take place at two dimensions, i.e., 
1. the base code that builds the AST API, denoted as the basetests, and
1. the `xxxparser` code that parses your xxx-language, denoted as the xxxparsertests, where xxx The latter should test against the specification of your language of choice, and tests are to be defined by you that specifically assess your new `xxxparser` that you've build. 

# basetests
## Framework
Explain the structure and requirements and criteria (or where to find their resources).

## Running the tests

Explain how to run the automated tests for this system

### Break down into end to end tests

Explain what these tests test and why

```
Give an example
```

### And coding style tests

Explain what these tests test and why

```
Give an example
```
# xxxparsertests

idem