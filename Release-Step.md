主要有四步驟:

```bash
# Merge code
git checkout main
git merge staging

# Build Obsidian Plugin
cd obsidian-novelmaker
npm install
npm run build
git add .
git commit -m "Update obsidian plugin"

# Release Tag
git tag {version}
git push
git push --tag

# Update Brew Formula
cd ..
git checkout staging
./update-formula.sh {version}
git add .
git commit -m "Update brew formula"
git checkout main
git merge staging
```