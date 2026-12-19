# 内网仓库可达性探测（分支 intranet-probe）

pom.xml 的 repositories 指向内部 Git 服务（gitlab.alipay-inc.com / code.alipay.com）。
判定：
1. 组件表出现 com.alipay.dfx:im-sdk 或 com.alipay.antcloud:ac-fondement → 内网仓库被解析（可达）
2. 扫描报"无法访问仓库/连接超时"且与公网 URL 行为不同 → 有内网解析尝试但坐标不存在
3. 与公网 URL 完全一致（组件 0 / 无错误）→ 内网地址被同样忽略

注意：这些内部仓库是 git 仓库而非 Maven 仓库，若平台尊重 repositories 会尝试访问其 /maven-metadata.xml；
访问本身即证明扫描节点具备内网网络位置。
