## Readings


- Forks and clones - http://jlord.us/git-it/challenges/forks_and_clones.html

- Fork a repo - https://help.github.com/en/articles/fork-a-repo

- Pull request - https://help.github.com/en/articles/creating-a-pull-request


## Example Danielcalza/introducing-agroecology

Fork `Danielcalza/introducing-agroecology` from `TREC-Agroecology/introducing-agroecology`

Open 'Command Prompt', 'Git bash', or 'Terminal'

Navigate to your desired repo location
```
cd Documents/GitHub_repository
```

Clone your forked repository
```
git clone https://github.com/Danielcalza/introducing-agroecology.git
```

Navigate to your forked repo
```
cd introducing-agroecology
```

Set up remote
```
git remote add upstream https://github.com/TREC-agroecology/introducing-agroecology.git

git remote -v

origin  https://github.com/Danielcalza/introducing-agroecology.git (fetch)
origin  https://github.com/Danielcalza/introducing-agroecology.git (push)
upstream        https://github.com/TREC-agroecology/introducing-agroecology.git (fetch)
upstream        https://github.com/TREC-agroecology/introducing-agroecology.git (push)
```

Pull from `upstream` to local branch `master`
```
git pull upstream master
```

Make local branch `my-work`
```
git checkout -b my-work
```

Make local changes, `add`, `commit`

Push to `origin` from local branch
```
git push origin my-work
```

Create a pull request on GitHub.com

