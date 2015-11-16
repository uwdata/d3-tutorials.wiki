## Git & Github

- Git Tutorials
  - [Git Official Docs](http://git-scm.com/doc)
  - [Visual Git Guide](http://marklodato.github.io/visual-git-guide/index-en.html)
  - [A Successful Branching Model](http://nvie.com/posts/a-successful-git-branching-model/)
- Github
  - Use Github's issue tracker, so you can refer to issues in your commit messages using # followed by issue no.
  - Working in a team? Use Github's [Pull Request](https://help.github.com/articles/using-pull-requests) so you can do code review. 
    - [Pull Request Workflows](http://cesium.agi.com/2013/10/08/GitHub-Pull-Request-Workflows/) by Patrick Cozzi 
  - Extras 
    - [Interactive Rebase](https://help.github.com/articles/interactive-rebase)
    - Need to merge multiple repos (e.g. using [datavore](https://github.com/StanfordHCI/datavore) in another project)?  Use [git subtree](https://help.github.com/articles/working-with-subtree-merge) and DO NOT use [git submodule](http://ayende.com/blog/4746/the-problem-with-git-submodules).
    - [Github Cheatsheet](https://github.com/tiimgreen/github-cheat-sheet#gitio)
- GUI
  - Using git with command line is generally fast but using [SourceTree](http://sourcetreeapp.com/) is easier  for reviewing your code before committing or committing a part of your changes and reduce chances that you will run a wrong command (such as push wrong branch to master).
  - [GitX](https://rowanj.github.io/gitx/) is a simple GUI that can also be started from the command line.
  

### FAQs  & Tips
- [Atomic Commit](http://en.wikipedia.org/wiki/Atomic_commit) is a good practice
- [Stash](http://git-scm.com/book/en/Git-Tools-Stashing) is useful when you have unfinished messy things and need to switch branches to work on something else.