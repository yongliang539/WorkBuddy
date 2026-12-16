# 添加应用说明

所有应用条目都维护在仓库根目录的 `apps.json` 中。页面会自动读取该文件的 `categories` 数组。

## 应用对象格式

```json
{
  "title": "应用名称",
  "description": "一句话说明应用用途",
  "url": "https://example.com",
  "tags": ["标签一", "标签二"]
}
```

字段说明：

- `title`：必填，应用名称。
- `description`：建议填写，简短说明用途。
- `url`：选填，公开访问地址。没有链接时可以留空或删除该字段。
- `tags`：选填，用于补充说明应用场景。

## 录入步骤

1. 打开 `apps.json`。
2. 在目标分类中找到 `apps` 数组。
3. 把应用对象加入数组。多个应用之间用英文逗号分隔。
4. 保存文件，提交到仓库主分支。
5. 刷新主页，确认应用已显示。

## 示例

把下面内容加入 `web` 分类的 `apps` 数组：

```json
"apps": [
  {
    "title": "个人作品集",
    "description": "展示 WorkBuddy 生成的网页与项目案例。",
    "url": "https://example.com/portfolio",
    "tags": ["展示页", "作品集"]
  }
]
```

## 新增分类

如需新增分类，请在 `categories` 数组中添加对象：

```json
{
  "id": "new-category",
  "name": "新分类名称",
  "code": "NEW",
  "description": "分类说明。",
  "examples": ["场景一", "场景二"],
  "apps": []
}
```

同时建议更新 `index.html` 中的 `FALLBACK_DATA`，保证离线预览也能看到新分类。

## 注意事项

- 不要写入账号密码、令牌或私有接口地址。
- 私有应用可以不填 `url`，只保留名称和说明。
- 分类名称保持简短，便于在主页卡片中展示。
- 提交前检查 JSON 格式是否正确，特别是逗号和引号。
