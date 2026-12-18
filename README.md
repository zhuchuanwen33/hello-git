# hello-git

我的第一个 GitHub 仓库，用来练习 Git 和 GitHub 的基本流程。

## 这个仓库里有什么

- `README.md`：就是你现在看到的说明文件
- `hello.txt`：一个最简单的文本文件，用来体验修改和提交

## 第一次推送是怎么完成的

1. 在本地文件夹里初始化仓库：`git init`
2. 把文件加入暂存区：`git add .`
3. 提交到本地历史：`git commit -m "第一次提交"`
4. 关联 GitHub 上的远程仓库：`git remote add origin git@github.com:zhuchuanwen33/hello-git.git`
5. 推送到 GitHub：`git push -u origin main`

## 以后改了文件怎么办

```bash
git add .
git commit -m "说明这次改了什么"
git push
```
