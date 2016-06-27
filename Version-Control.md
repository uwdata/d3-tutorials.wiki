## Git & Github

- Git Tutorials
  - [Git Official Docs](http://git-scm.com/doc)
  - [**Atlassian's Git Tutorials**](https://www.atlassian.com/git/tutorials/)
  - [Visual Git Guide](http://marklodato.github.io/visual-git-guide/index-en.html)
  - [A Successful Branching Model](http://nvie.com/posts/a-successful-git-branching-model/)
- Github
  - **[Guide](https://guides.github.com/)**
  - Use Github's issue tracker, so you can refer to issues in your commit messages using # followed by issue no.
  - Working in a team? Use Github's [Pull Request](https://help.github.com/articles/using-pull-requests) so you can do code review.     
  - [Github Cheatsheet](https://github.com/tiimgreen/github-cheat-sheet#gitio)
- GUI
  - Using git with command line is generally fast but using [**SourceTree**](http://sourcetreeapp.com/) is easier  for reviewing your code before committing or committing a part of your changes and reduce chances that you will run a wrong command (such as push wrong branch to master).
  - [GitX](https://rowanj.github.io/gitx/) is a simple GUI that can also be started from the command line.  

### FAQs  & Tips
- **[Atomic Commit](http://en.wikipedia.org/wiki/Atomic_commit) is a good practice**
- [Stash](http://git-scm.com/book/en/Git-Tools-Stashing) is useful when you have unfinished messy things and need to switch branches to work on something else.
- [Interactive Rebase](https://help.github.com/articles/interactive-rebase) is useful for making your commit logs cleaner. 

- Need to merge multiple repos (e.g. using [datavore](https://github.com/StanfordHCI/datavore) in another project)?  Use [git subtree](https://help.github.com/articles/working-with-subtree-merge) and DO NOT use [git submodule](http://ayende.com/blog/4746/the-problem-with-git-submodules).

- To make `git push` only push current branch by default, try `git config --global push.default current`

#### Three ways to merge a pull request

- Github's merge squash = `git rebase -i master` and squash all commits + push result to master

- Github merge =  `git checkout master && git merge <branch> —no-ff`

- If you want linear history without squashing, manually do `git checkout master && git merge <branch>`  (without `—no-ff`)  would make the result linear too.
