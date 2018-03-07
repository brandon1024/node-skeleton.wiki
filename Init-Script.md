# Init Script
```
# Run once to set up the new project repository from the node-skeleton boilerplate
# This was tested and works correctly. After doing an npm install, the server should start
# without error.

WORKINGDIR=<INSERT WORKING DIRECTORY HERE>
PROJECTNAME=<INSERT NEW PROJECT NAME>
NEWREPOURL=<NEW REPOSITORY URL>

cd $WORKINGDIR
git clone https://github.com/brandon1024/node-skeleton.git

# Remove history
mv node-skeleton $PROJECTNAME
cd $PROJECTNAME
rm -rf .git

# Reconstruct repository
git init
git add .
git add -f .idea
git reset -- .idea/workspace.xml
git commit -m "Initial commit"

git remote add origin $NEWREPOURL
git push -u origin master
```