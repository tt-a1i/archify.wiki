## Python 包和同名源码文件，应该指向哪一个？

Ansible v2.18.7 的集成测试把 `subpkg_with_init.py` 和 `subpkg_with_init/__init__.py` 放在同一目录。调用方从这个名字导入三个函数。包提供了全部三个，另一份文件的同名函数会主动抛错。上游给三个结果都写了断言。[调用方第 10–12 行](https://github.com/ansible/ansible/blob/a7e289870529620963946ee00bbc374404d8ff4b/test/integration/targets/collections/collection_root_user/ansible_collections/testns/testcoll/plugins/modules/uses_leaf_mu_module_import_from.py#L10-L12) · [上游断言](https://github.com/ansible/ansible/blob/a7e289870529620963946ee00bbc374404d8ff4b/test/integration/targets/collections/posix.yml#L113-L118)

| 对照 | 结果 |
| --- | --- |
| CPython 3.13 | 从固定源码直接导入，得到包的 `__init__.py`。实际调用三个函数，全部返回了上游断言的字符串。 |
| 公开 Labs `bf0a29e7` | 在这份 collection 测试目录捕获 52 个 Python 文件、108 条导入。第 10 行标记为已解析，却指向同名的 `.py`。只看已解析数量会漏掉这个错误。 |
| Draft #1216（`297a2089f`） | 每个搜索目录内先找包的初始化文件，再找同名模块。108 条记录中只改正了这一个目标。另一组 pluggy 变更前后的 235 条导入记录逐条与上一版相同。 |

新增回归覆盖绝对和相对导入、与命名空间目录同名的普通模块，以及较早搜索目录里的模块。先在父版本观察到失败，再在候选版本运行，231 项模块测试通过。此提交以条件导入修复 #1213 为基线。从重复构建的 ZIP 解包重跑 Ansible 和 pluggy，原始事实与源码版相同。这轮实测使用标准 Python 加载器和 Ansible 的固定测试源码；完整 Ansible 集成套件另有自己的运行环境。[包入口修复 #1216](https://github.com/tt-a1i/archify/pull/1216) · [基线 #1213](https://github.com/tt-a1i/archify/pull/1213)

<details>
<summary>用同一份 Ansible 源码比较公开 Labs、Draft #1216 和 Python</summary>

准备 Git、Node 22、npm 和 Python 3.13。分析根目录是单个 collection 测试目录。Python 进程直接从该目录加载包，无须安装 Ansible。默认运行固定的 Labs 版本。复核 Draft #1216 时，先执行 `export ARCHIFY_REF=297a2089fe7eaefac8eb89bb46af06e85c1f762e`。两次运行的预期目标分别为 `subpkg_with_init.py` 和 `subpkg_with_init/__init__.py`。

```sh
set -eu
w=$(mktemp -d)
git init -q "$w/ansible"
git -C "$w/ansible" fetch -q --depth=1 https://github.com/ansible/ansible.git a7e289870529620963946ee00bbc374404d8ff4b
git -C "$w/ansible" checkout -q FETCH_HEAD -- test/integration/targets/collections/collection_root_user
root="$w/ansible/test/integration/targets/collections/collection_root_user"
git init -q "$w/archify"
git -C "$w/archify" fetch -q --depth=1 https://github.com/tt-a1i/archify.git "${ARCHIFY_REF:-bf0a29e7664f52973d06a8e6a608df2db1ecbd39}"
git -C "$w/archify" checkout -q --detach FETCH_HEAD
(cd "$w/archify/archify/modules/code-analysis" && npm ci --ignore-scripts --no-audit --no-fund)
BAUIFY_PYTHON="$(command -v python3.13)" node "$w/archify/archify/bin/archify.mjs" code-analysis check "$root" --language py --fail-on never --json --out "$w/facts" > "$w/receipt.json"
python3.13 -I -B -S - "$root" "$w/facts/raw-facts.json" <<'PYCODE'
from pathlib import Path
import importlib
import json
import sys

root = Path(sys.argv[1]).resolve()
sys.path.insert(0, str(root))
module = importlib.import_module("ansible_collections.testns.testcoll.plugins.module_utils.subpkg_with_init")
edges = json.loads(Path(sys.argv[2]).read_text())["imports"]
site, = [e for e in edges if e["from"].endswith("/uses_leaf_mu_module_import_from.py") and e["line"] == 10]
print("Code Analysis", site["to"])
print("Python", Path(module.__file__).relative_to(root))
print(module.thingtocall(), module.submod_thingtocall(), module.cousin_submod_thingtocall(), sep="\n")
PYCODE
```

</details>

[返回团队验证记录](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Validation)
