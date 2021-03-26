Commands used at creating this repository.

### Creation of branch dice

```sh
git clone https://github.com/dice-group/dice-ckan.git
cd dice-ckan/

git checkout --orphan dice
git rm -rf .
echo "# CKAN DICE" > README.md
git add README.md 
git commit -m 'readme'
git push
git push --set-upstream origin dice
```

Afterwards, the dice branch was set to default in the GitHub settings.


### Creation of branch dice-ckan-2.9.2

```sh
git clone https://github.com/dice-group/dice-ckan.git dice-ckan-code
git checkout master
git checkout tags/ckan-2.9.2
git checkout -b dice-ckan-2.9.2
git push --set-upstream origin dice-ckan-2.9.2
```