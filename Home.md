## Usage
Cloning the repo so that skeleton can remain as a remote
```bash
git clone git@github.com:benjaminpearson/skeleton-node.git <new-project>
cd <new-project>
git remote rename origin skeleton
git remote add origin git@github.com:benjaminpearson/<new-project>.git
git push -u origin master
```

To pull new changes, create a new branch then
```bash
git fetch skeleton
git merge skeleton/master
```
