## Overview
Commit best practices based [Angular](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit). Note that any text inside <> refers to something you will type, e.g., text in the guidance below that looks like this \<typethis\>(\<yes\>) would look like `typethis(yes)` in your text editor, command window, or weapon of choice. And \<BLANK LINE\> means enter a manual carriage return. So, the resulting [best-practice commit](#best-practice) would be

## Best practice
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

## Details
* ```<type>(<scope>): <subject>```
  * ```<type>``` is mandatory and can be any one of the following strings of text listed below that comes before the colon. For details on what the text string refers to read the text that comes after the colon.
    * `build`: changes that affect the build
    * `docs`: documentation changes
    * `feat`: a new feature
    * `fix`: a bug fix
    * `perf`: code performance changes
    * `refactor`: changes to the code base that don't fix a bug or add a feature
    * `style`: stylistic changes to the code
    * `test`: changes or additions to tests
  * ```<scope>``` is optional and I have struggled with trying to come up with best practices based on advice from others. Instead, it seems natural to place the name of the function here or the context, e.g., CRANv1.0.0, hotfix1.0.2, etc. Essentially the scope helps when searching issues, so think of one or two words that will help the future you find this issue when it is closed or you need to update your NEWS feed.
    * `myfunction`: the function name that the change pertains to
    * `version`: the version that you are working on
    * `hotfix2`: the fix that you are currently working on
  * ```<subject>``` is a succinct (<50 characters) description of the change that starts with a lower-case letter and does not end in a full stop.
* ```<BLANK LINE>```
* ```<Body>```
  * Include information on the motivation for the change and contrast the change with previous behaviour.
  * Limit body lines to 80 characters each
  * Consider using `*` to insert bullet points.
* ```<BLANK LINE>```
* ```<Footer>```
  * Include information about breaking previous commits and GitHub issues that are closed by the commit using `#<[0-9]+` for the issue number. You could also reference people here using `@<githubname>` if you wish for someone to comment on your commit or be notified of the changes.
  * Limit footer lines to 80 characters each

## Further notes
  * Do not be afraid to include a lot of information for the future you or for other followers of the code in the Body section. Only the first 60 or so characters of the top row will be visible on github or when you use `git log --oneline` in the command window, so don't feel like you are cluttering things by making a long commit message. Verbosity is good here!
  * I have found excellent examples of commit messages on [Dev](https://dev.to/search?q=commit%20message)
  * Feel free to edit this Wiki if you have more guidance.