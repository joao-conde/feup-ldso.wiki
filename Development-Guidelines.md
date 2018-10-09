We follow [git-flow](https://datasift.github.io/gitflow/IntroducingGitFlow.html), with some additions to naming convention.

## Branch Naming
All changes are forks from the ```develop``` branch or its forks, except hotfixes which may be fork the master branch directly (as dictated by git-flow).

All branches are named as follows:
```<type>/<component>-<hyphen-separated-name>```

```<type>``` is one of the following:
* ```feature``` for new features and non-emergency bug fixes;
* ```enhancement``` for enhancements and engineering tasks;
* ```hotfix``` for emergency bug fixes.

```<component>``` is one of the following:
* ```mobile``` for new development on the Mobile app;
* ```web``` for new development on the Web app;
* ```server``` for new development on the Server.

