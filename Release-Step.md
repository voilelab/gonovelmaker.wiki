主要有四步驟:

# Merge code from staging to main

可以用發 PR 的方式

# Build Obsidian Plugin

這步驟目前會因為 main branch 的更新自動觸發

```bash
cd obsidian-novelmaker
npm install
npm run build
git add .
git commit -m "Update obsidian plugin"
```

# Release Tag

需要去戳 [Github Action](https://github.com/voilelab/gonovelmaker/actions/workflows/create-tag.yml)

```bash
git tag {version}
git push
git push --tag
```

# Update Brew Formula

會跟著上一步自動更新並且發 PR

```bash
cd ..
git checkout staging
./update-formula.sh {version}
git add .
git commit -m "Update brew formula"
git checkout main
git merge staging
```

