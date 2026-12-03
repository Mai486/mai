# 图标库

图标文件都放在这个文件夹里，根目录的 `图标库.json` 是订阅文件。

## 命名规则

- 每张图用 PNG 格式，文件名：`角色名+序号.png`，序号从 1 开始，中间不要空格
  - 例如：`丹恒1.png`、`芙莉莲1.png`、`芙莉莲2.png`
- 同一个角色可以有多张，序号依次往后排

## JSON 规则

每加一张图，就在根目录 `图标库.json` 的 `icons` 里加一条：

```json
{
  "name": "芙莉莲",
  "url": "https://raw.githubusercontent.com/Mai486/mai/main/图标库/芙莉莲1.png"
}
```

- `name` 只写角色名，不带序号（同一个角色的多张图 name 相同）
- `url` 是这张图在 GitHub 上的 raw 直链，格式固定：
  `https://raw.githubusercontent.com/Mai486/mai/main/图标库/<文件名>`

## 订阅地址

图标传好、JSON 更新后，用这个地址导入：

https://raw.githubusercontent.com/Mai486/mai/main/图标库.json
