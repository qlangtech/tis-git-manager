
## 生成本地Release文件

com.qlangtech.tis.git.GenerateChangList

mvn compile exec:java -Dexec.mainClass=com.qlangtech.tis.git.GenerateChangList


## Github生成Release

com.qlangtech.tis.git.Main


## Release 后需要更新本地pom 版本，并且push内容到git仓库中

入口类 `com.qlangtech.tis.git.ChangVersionAndPush`。版本号常量在 `GenerateChangList.java` 中维护
（`newVer` / `oldVer`，如 `newVer = "5.2.0" + "-SNAPSHOT"`、`oldVer = "5.1.0"`），
已推送成功的仓库记录在 `.tmp/changVersionAndPush_<newVer>.log`，中断重跑会自动跳过。

完整执行脚本（在 `/opt/misc/tis-git-manager` 目录下可直接复制运行）：

```bash
cd /opt/misc/tis-git-manager

# 必须先设置，否则 jgit push 报 SshSessionFactory "sch" is null
export GIT_SSH=/usr/bin/ssh

mvn -o compile exec:java -Dexec.mainClass=com.qlangtech.tis.git.ChangVersionAndPush
```

注意事项：

- 运行前确认各仓库工作区干净：脚本对 `Revions` 策略仓库改 `<revision>`/`<version>` 后会
  `git add .` → commit → push，工作区里已有的未提交内容会被一并提交
- SSH 免密须预先配好（gitee + github，`ssh -T git@gitee.com` / `ssh -T git@github.com` 可验证）
- 中途失败直接重跑即可，断点续传依赖上面提到的 `.tmp/changVersionAndPush_<newVer>.log`
