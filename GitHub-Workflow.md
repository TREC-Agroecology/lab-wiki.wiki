## Readings


- Forks and clones - http://jlord.us/git-it/challenges/forks_and_clones.html

- Fork a repo - https://help.github.com/en/articles/fork-a-repo

- Pull request - https://help.github.com/en/articles/creating-a-pull-request


## Example Danielcalza/introducing-agroecology

Fork `Danielcalza/introducing-agroecology` from `TREC-Agroecology/introducing-agroecology`

- Forks and clones - http://jlord.us/git-it/challenges/forks_and_clones.html

- Fork a repo - https://help.github.com/en/articles/fork-a-repo

Open 
'Command Prompt'.

Navigate to your desired repo location.
```cd Documents/GitHub_repository```


Clone your forked repository.
```git clone https://github.com/Danielcalza/introducing-agroecology.git```


Navigate to your forked repo.

```cd introducing-agroecology```

Set up remote.

```git remote add upstream https://github.com/TREC-agroecology/introducing-agroecology.git```

git remote -v

origin  https://github.com/Danielcalza/introducing-agroecology.git (fetch)
origin  https://github.com/Danielcalza/introducing-agroecology.git (push)
upstream        https://github.com/TREC-agroecology/introducing-agroecology.git (fetch)
upstream        https://github.com/TREC-agroecology/introducing-agroecology.git (push)

```

## Practice exercise. 

Add or make a change to `README.md`, commit, and push.


```
git add README.md
git commit -m 'README.md: some changes'
git push origin master

```

Go to GitHub.com and create a pull request.

- Pull request - https://help.github.com/en/articles/creating-a-pull-request


Wait for comments or merge for pull request.


After pull request merge, sync `upstream` with `origin`.
```git pull upstream master```


Celebrate!
