## Branch naming

Each new branch must contain one of the following prefixes:

`config/` - changes or additions related to the configuration and various site settings.  
`nuxt/` - update or addition related directly to nuxt. For example, adding modules nuxt.  
`style/` - add, bug fix and update styles.  
`page/` - create/upd a new page.  
`comp/` - create/upd a new component.  
`fix/` or `upd/` - in any incomprehensible situation.  
`README` - update for the README.md file only.  
`next/` - new stage in development.

## Fast merge (through DEVELOP branch)

```shell
$ git checkout master && git pull && git checkout develop && git merge master
$ git branch README develop && git checkout README
# or
$ git checkout -b README develop
# Development
$ git add . && git commit -m ".md" && git push -u origin README:develop
# Pull Request
$ git checkout develop && git pull
# Development, testing, prerelease
$ git add . && git commit -m ".md" && git push
```
