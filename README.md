# YASA-Engine PoC Target (parse-stage, bounded, non-destructive)

针对 YASA 开源扫描引擎（antgroup/YASA-Engine）解析阶段的定向测试包。
仅含配置解析面与有限资源探测，**不含** build script / 命令执行逻辑。
回调服务器: http://43.154.69.71:8000

## 文件与触发面

| 文件 | 触发面 | 回调路径 |
|---|---|---|
| `pom.xml` | Maven repositories (Spring 识别会读) | `http://43.154.69.71:8000/ssrf-maven/poc01/*` |
| `settings.gradle` | Gradle pluginManagement | `http://43.154.69.71:8000/ssrf-gradle/poc11/*` |
| `package.json` / `package-lock.json` / `.npmrc` | npm resolved / registry | `http://43.154.69.71:8000/ssrf-npm/poc02/*` |
| `requirements.txt` | PyPI 直接 URL | `http://43.154.69.71:8000/ssrf-pypi/poc04/*` |
| `deep_nest.py` | Python 解析深嵌套 AST | 无回调（资源探测） |
| `deep_nest.js` | JS 解析深嵌套 AST | 无回调（资源探测） |
| `deep_nest.java` | Java 解析深嵌套 AST | 无回调（资源探测） |
| `deep_nest.go` | Go 解析深嵌套 AST | 无回调（资源探测） |
| `big_source.py` | 超大单文件解析 | 无回调（资源探测） |
| `symlink-etc-passwd` | 符号链接跟随探测 | 无回调（读文件验证） |

## 说明
- 深嵌套 AST 文件按 500~2000 层控制，避免直接打挂共享节点，用于观测平台超时/限流行为。
- 符号链接为无害探测（指向 /etc/passwd，仅验证是否被跟随读取）。
- 若平台 egress 全禁，SSRF 回调不会到达，属预期；可通过扫描报告/超时判断解析是否执行。
