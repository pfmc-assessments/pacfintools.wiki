Best practices based on the [Angular change log](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit) for commits in the PacFIN.Utilities repository.

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

* ```<type>(<scope>): <subject>```
  * ```<type>``` is mandatory and can be one of the following: 
    * build: changes that affect the build
    * docs: documentation changes
    * feat: a new feature
    * fix: a bug fix
    * perf: code performance changes
    * refactor: changes to the code base that don't fix a bug or add a feature
    * style: stylistic changes to the code
    * test: changes or additions to tests
  * ```<scope>``` is optional and can be one of the following:
    * 
    *
  * ```<subject>``` is a succinct description of the change
  * Limit to 50 characters
  * No dot(.) at the end of the subject
  * Start subject with a lower-case letter
* ```<BLANK LINE>```
* ```<Body>```
  * Include information on the motivation for the change and contrast the change with previous behaviour.
  * Limit body lines to 80 characters each
* ```<BLANK LINE>```
* ```<Footer>```
  * Include information about breaking previous commits and GitHub issues that are closed by the commit
  * Limit footer lines to 80 characters each
