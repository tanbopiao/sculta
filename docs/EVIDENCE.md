# EVIDENCE · 声称即对账

## 声称即对账表

| 产品声称 | 证据类型 | 如何复现 | 预期结果 |
| --- | --- | --- | --- |
| 零安装 WASM 一条命令出模＋渲染＋图纸 | quickstart 可跑 | 见下方一键复现 | 生成 `flange.glb`、`flange.png`、`flange.svg` 三个产物 |
| 纯 Rust 单二进制 ~1.7–1.8 MB（原生） | 构建实测 | clone 后 `cargo build --release`，查 `target/release/sculta` 体积 | 二进制体积在 MB 量级，非百 MB 级 |
| 冷启动评测＋GLB 导出 15.3 ms 量级（对比 headless Blender ~1306 ms） | 基准数据（README 基准表） | 按 README 基准节在本机重跑 12 模型套件 | 数量级一致；绝对值随机器浮动 |
| 严格流形 CSG 布尔、事务性快照 | 功能实测 | `sculta eval --strict` 跑 README 示例；非法输入报错而非输出坏网格 | 非法操作 fail-closed |
| MCP server 四工具、schema 预算 ~900 tokens | MCP 实测 | `sculta-mcp` 接入客户端后列工具 | 四工具可见，schema 体积同量级 |

> 性能绝对值依赖机器与环境，以本机重跑为准；本表不承诺跨机一致的具体毫秒数。

## 一键复现

```bash
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg
```

（管道语言示例见 README Quickstart；`eval` 从 stdin 读取 Sculta-Pipe 脚本。）

## 回链

维护者站点与成果总册：[huodouai.com](https://huodouai.com)
