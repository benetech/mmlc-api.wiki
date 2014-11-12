MathMLCloud uses the _fork and pull_ model of development to manage code commits. To contribute changes, the basic model is this:
* Fork this repository to your own account, such as `github.com/MY_ACCOUNT_NAME/mmlc-experiments`.
* Clone that repository to your local environment.
```
git clone https://github.com/MY_ACCOUNT_NAME/mmlc-experiments.git yourProjectName
```
* Make changes and commit
* Push to your fork.
* Create a pull request.

The [Github help page](https://help.github.com/articles/using-pull-requests/) describes this flow in more detail.

To pull in the latest changes from the original repo:
* Add the original project as a remote called "upstream".
```
git remote add upstream https://github.com/benetech/mmlc-experiments.git
```
* Fetch and merge from upstream.
```
git fetch upstream
git checkout master
git merge upstream/master
```

See the Github help pages for [adding an upstream remote](https://help.github.com/articles/configuring-a-remote-for-a-fork/) and [syncing with it](https://help.github.com/articles/syncing-a-fork/) for more information.