# 盼盼工作台 / PanPan Workbench

盼盼工作台是一款面向设计素材与图像生成的 Windows 桌面工作台：在无限画布上管理参考图、生成结果与历史任务，用底部输入台选择本次参考图并提交生成。

![盼盼工作台 2.1.1 首页 · 任务输入与模型选择](docs/preview/11d24951-d635-46cf-8264-02ddda752ca6.png)

![盼盼工作台 2.1.1 无限画布 · 图片节点与生成链路](docs/preview/QQ_2026-12-12_19-53-29.png)

> 配图为 **v2.1.1 实机截图**；v1.0.0 历史截图已从首页移除。

**下载最新版**：<https://github.com/huang957201826-cyber/panpan-workbench/releases/latest> —— 下载 Windows 安装包（`.exe`）后直接运行安装。

> 安装包未做 Authenticode 代码签名，首次安装 Windows 可能提示 SmartScreen；选择「更多信息 → 仍要运行」即可。Release 页提供 SHA256 供校验。
>
> `v2.0.0` 完成工作台重构：首页与画布统一输入台、云端 API 生图、全屏图片查看器、新用户本地引擎向导。从 1.8 升级请先手动备份数据。

## 功能

- **无限画布**：图片素材与生成结果都是画布节点，可拖动、缩放、选中、删除和右键设为参考图。
- **参考图选择器**：输入台只负责本次生成要用的素材；输入台删除不删画布，画布删除会让输入项显示缺失并禁止提交。
- **生图任务**：支持多模型配置、尺寸/质量/数量/格式、遮罩、批量提示词与历史复用。
- **技能与配方**：三栏技能库，支持分类、收藏、置顶、常用、参数槽与负向提示词；可一键注入输入框，也可编辑、删除任意已存配方。技能随 ZIP 备份一起导出与恢复。
- **Lovart 技能库**：内置 27 条空间、建筑、室内视觉与电商技能；按分类/优先级/关键词筛选，按输入契约生成表单，确认交付规格后一键填入输入台，不自动提交。技能包为构建时只读快照。
- **历史与收藏**：任务卡片、九宫格历史、收藏夹、下载与配置复用。
- **MCP 本机服务**：默认关闭，可按需开启只读查询与经确认的写入。
- **备份恢复**：ZIP v5 覆盖任务、Agent 对话、收藏夹、技能、保存的工作流和结果图；恢复前自动生成安全快照。
- **自动更新**：客户端检查 GitHub Releases，确认后下载、校验 Tauri updater 签名并安装。

## 安装

1. 从 [Releases 最新版](https://github.com/huang957201826-cyber/panpan-workbench/releases/latest) 下载 Windows 安装包（`PanPan.Workbench_<版本>_x64-setup.exe`）。
2. 运行安装程序，按提示安装到当前用户目录。
3. 首次启动需要系统已安装 WebView2。Windows 10/11 通常已自带；缺失时请先安装 Microsoft Edge WebView2 Runtime。

升级时直接运行新版本安装包覆盖安装。卸载默认保留应用数据；卸载程序中的“删除应用数据”复选框才会删除数据目录。

## 首次配置

打开“应用 → 偏好设置 → API”，填写自己的 OpenAI 兼容接口：

- `Base URL`：例如 `https://api.openai.com/v1` 或兼容服务地址。
- `API Key`：只保存在本机，使用 Windows DPAPI 加密，不写入导出备份。
- 模型：填写服务商支持的图像模型名称；**多个模型用英文逗号分隔**，即可在输入台的「模型」下拉里切换。下拉底部的「管理模型列表…」可直接回到这里修改。

仓库预置了「特惠 API」配置，可直接使用其注册入口获取 Key：

- 注册（**含返利**）：<https://api.tehui.xyz/sign-up?aff=rf9W>
- Base URL：`https://api.tehui.xyz/v1`
- 模型：`gpt-image-2.5`

预置中的 Key 为空，需要自行注册后填写。第三方服务的可用性、计费与数据处理以其条款为准。

## MCP 配置

MCP 是可选的本机服务，**默认关闭**。在「设置 → MCP Server」开启，改端口、查看/轮换 token、复制客户端配置和测试连接都在这一页。

- 只绑定 `127.0.0.1`（不可改成 `0.0.0.0`），请求必须带 `Authorization: Bearer <token>`；Host / Origin 也会校验为本机。
- 传输方式为 Streamable HTTP，端点固定为 `http://127.0.0.1:7331/mcp`（端口可改，默认 7331）；健康检查为 `GET /health`。
- token 使用 Windows DPAPI 加密保存；关闭服务会自动轮换 token，旧 token 与已粘贴的客户端配置立即失效。
- 数据来源是当前客户端的数据目录：项目/方案/画板/素材/技能/API 配置读 `workbench.db`，任务与保存的工作流读 `data.db`。
- 只读工具：`project.list`、`scheme.list`、`canvas.list`、`artboard.list`、`asset.list`、`task.list`、`task.get`、`image.get`、`settings.get`、`skill.list`、`workflow.list`、`workflow.get`、`diagnostics.get`、`backup.verify`。
- 写入工具：`task.create`、`image.attach`，**默认关闭**，需在设置页二次确认开启；开启后每次写入都会在设置页弹出确认（执行写入时请保持设置页打开）。当前版本确认后只回执，不会实际创建任务。
- 只读结果不含本机路径与密钥：画布只返回节点摘要，素材只返回元数据，API 配置只返回主机名，`keyRef` 与 token 不出现在工具结果里。
- 不要把端口或 token 暴露到公网；token 泄露后立即在设置页点「轮换 token」。

客户端配置示例（复制自设置页，token 换成你自己的）：

```json
{
  "mcpServers": {
    "panpan-workbench": {
      "url": "http://127.0.0.1:7331/mcp",
      "headers": {
        "Authorization": "Bearer <在设置页生成的 token>"
      }
    }
  }
}
```

命令行验收（可选）：

```powershell
curl.exe -s http://127.0.0.1:7331/health -H "Authorization: Bearer <token>"
# {"ok":true,"version":"2.0.0","writeEnabled":false,"toolCount":16}
```

`toolCount` 是当前可用工具数量（包含默认关闭的写入工具）；实际端口以设置页显示为准。MCP 只在客户端可用，网页预览没有本机服务。

## 本地兼容 API（ToonFlow）

工作台内置一个给本机工具用的 ToonFlow 兼容 API，**默认不启动**，不开启时不会监听任何端口。

- 开启方式：启动客户端前设置环境变量 `PANPAN_ENABLE_LOCAL_API=1`。服务固定监听 `127.0.0.1:47821`，没有改成 `0.0.0.0` 的开关，局域网与公网都访问不到；Host 不是 `127.0.0.1`、`localhost` 或 `[::1]` 的请求一律 403。
- 默认 `local` 模式：项目、画布、素材、AI 模型等读接口直接可用；写接口必须配置 `PANPAN_LOCAL_API_TOKEN`，用 `Authorization: Bearer <token>` 或 `?token=<token>` 传入，未配置 token 时写操作一律 403。
- `PANPAN_LOCAL_API_MODE=token`：读写接口都要求 token，适合把端口交给本机其他工具时收紧权限。
- 命令行示例：

```powershell
$env:PANPAN_ENABLE_LOCAL_API = "1"
$env:PANPAN_LOCAL_API_TOKEN = "<自己生成的长随机串>"
curl.exe -s http://127.0.0.1:47821/api/ai/models -H "Authorization: Bearer $env:PANPAN_LOCAL_API_TOKEN"
```

该端口只有 token 与回环校验两道边界，不要把端口转发到公网；token 泄露后立即更换并重启客户端。

## 数据目录与备份

默认数据目录在安装目录下的 `data/`，可在“偏好设置 → 数据管理”查看和更改。升级、重装或回滚前建议先导出备份。

- 数据库、图片、缩略图与索引都在数据目录中。
- API Key 使用 Windows DPAPI 加密且不进入 ZIP 备份；换用户或换机器后无法直接解密，只能重新填写。
- “导出数据”生成的 ZIP 可恢复配置、任务、画布、图片、Agent 对话、收藏夹、技能与保存的工作流；备份不会包含 API Key、MCP token、签名私钥或本机路径。
- 删除任务、画布或项目前会尝试写入删除快照，快照同样包含技能。
- **技能删除后不可撤销**，删除前建议先导出一次 ZIP 备份。

## 自动更新

- 更新源：<https://github.com/huang957201826-cyber/panpan-workbench/releases/latest/download/latest.json>
- 左下角显示当前版本，点击可检查更新；启动后也会延迟检查一次。
- 发现新版本会先询问，确认后才下载；下载完成并通过 Tauri updater 签名校验后，才提供“立即重启安装”。
- 网络失败、无新版本、下载失败都会在面板中显示状态。
- 更新清单 `latest.json`、安装包与 `.sig` 都由同一个 GitHub Release 提供；验签公钥内置在客户端，**签名私钥不随仓库分发**。
- GitHub 会把 Release 资产名中的空格转成点，因此资产名为 `PanPan.Workbench_<版本>_x64-setup.exe`；`npm run updater:manifest` 已按该规则生成下载地址。文件名变化不影响安装。

维护者发版时需同步两处地址：`src/lib/appUpdate.ts` 的 `UPDATE_ENDPOINT` 与 `src-tauri/tauri.conf.json` 的 `plugins.updater.endpoints`。

生成更新签名密钥（私钥不要提交）：

```powershell
npx tauri signer generate -w "$env:TEMP\panpan-updater.key"
```

把生成的 `.pub` 内容写入 `tauri.conf.json` 的 `plugins.updater.pubkey`。构建更新包时设置：

```powershell
$env:TAURI_SIGNING_PRIVATE_KEY = "$env:TEMP\panpan-updater.key"
$env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = "<私钥密码>"
npm run tauri:build
```

`bundle.createUpdaterArtifacts` 已开启，构建会生成安装包与 `.sig`。将安装包、`.sig` 和 `latest.json` 一起上传到 GitHub Release。构建后可用 `npm run updater:manifest` 生成 `latest.json`（输出到 `src-tauri/target/release/latest.json`）。

## 构建

要求：Node.js 20+、Rust stable、Windows 10/11、WebView2。

```powershell
npm install
npm run build
npm test
npm run test:interaction
cargo test --manifest-path src-tauri/Cargo.toml
npm run tauri:build
```

`npm run test:interaction` 是 CI 的独立门禁：在 jsdom 里按真实浏览器的 `pointerdown → mousedown → click` 顺序点击下拉选项，断言菜单不会被提前卸载且参数确实写回，同时校验新用户默认视图。

仓库根目录的 `.npmrc` 固定了 `legacy-peer-deps=true`，用于绕开 npm 10.9.x 在解析部分可选 peer 时的已知缺陷，`npm install` / `npm ci` 行为一致。

`npm run tauri:build` 产物在 `src-tauri/target/release/bundle/nsis/`。第三方许可清单由 `npm run notices` 生成（需 cargo-about 0.9.2），结果提交在 `src/assets/third-party-notices.txt`。

内置界面字体为 **Noto Sans SC Subset**（SIL OFL 1.1 的子集衍生版，约 1 MiB）与 **Maple Mono NF CN Subset**（OFL 1.1）；许可全文见应用内“设置 → 关于 → 第三方许可”与 `src/assets/third-party-notices.txt`。

## 已知限制

- 仅验证 Windows 10/11 x64；macOS / Linux 未测试。
- 安装包没有 Authenticode 代码签名，可能出现 SmartScreen / 杀软提示。
- 自动更新依赖 GitHub Releases；无法访问 GitHub 时需要手动下载覆盖安装。
- 错误提示尚未按类型细分，部分失败只显示原始信息。
- `npm audit` 仍有 **7 条 low**，全部来自 KaTeX 原型污染公告 [GHSA-238p-pmpm-9mq7](https://github.com/advisories/GHSA-238p-pmpm-9mq7)（影响 `katex < 0.18.2`）及其在 `@streamdown/math`、`mermaid` 渲染链上的传递告警；上游尚未发布兼容修复，为保留数学公式与图表渲染未做功能裁剪。**critical / high / moderate 已全部清零。**
- KaTeX 同时打包 woff2 / woff / ttf 冗余副本约 0.6 MiB，不影响功能。
- 旧画布中未迁移的参考图不会自动变成画布图片节点。
- 侧边栏「工作流」为 Lovart 技能/路线图入口，不再是占位页；无限画布、项目/收藏、技能库等核心模块已完成。
- 模型下拉的可选项取决于你在 API 配置里填写的模型列表；只填一个模型时下拉只有一项，可用「管理模型列表…」增补。
- 本版为 `v2.0.0`；升级前建议先备份数据。
- 工作流连线实时跟手仍为后续增强；本版保证节点拖动按帧跟手、落点、参数和撤销正确。
- Windows 10 的深色标题栏、部分 DPI / 输入法组合可能仍有细节差异。

## 安全

如发现漏洞，请不要公开提交 Issue，使用 [GitHub 私有漏洞报告](https://github.com/huang957201826-cyber/panpan-workbench/security/advisories/new)，详见 [SECURITY.md](SECURITY.md)。

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

本项目以 MIT 许可发布，详见 [LICENSE](LICENSE)。

本项目基于 [CookSleep 的 GPT Image Playground](https://github.com/CookSleep/gpt_image_playground) 修改而来，保留上游 MIT 版权声明，并在其基础上加入盼盼工作台自己的修改与发布材料。感谢上游作者与所有第三方依赖作者；完整第三方许可见应用内“设置 → 关于 → 第三方许可”。
