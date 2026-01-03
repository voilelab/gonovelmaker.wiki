主要有四步驟:

```bash
# Merge code
# 可以用發 PR 的方式
git checkout main
git merge staging

# Build Obsidian Plugin
# 這部目前會因為 main branch 的更新自動觸發
cd obsidian-novelmaker
npm install
npm run build
git add .
git commit -m "Update obsidian plugin"

# Release Tag
# 需要去戳 Github Action
git tag {version}
git push
git push --tag

# Update Brew Formula
# 會跟著上一步自動更新並且發 PR
cd ..
git checkout staging
./update-formula.sh {version}
git add .
git commit -m "Update brew formula"
git checkout main
git merge staging
```

# Create release tag

<img width="1885" height="816" alt="image" src="https://github.com/user-attachments/assets/6fc2d8a6-e867-4ff5-bd4f-050ead674481" />

