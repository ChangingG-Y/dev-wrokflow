# YApi 兼容 Swagger 生成规则

## 背景

YApi 对 Swagger 2.0 的 `allOf` + `$ref` 解析较弱，会把多接口的 `data` 字段混在一起。需要生成一份展开版 Swagger JSON 供 YApi 导入。

## 生成时机

在方案设计的接口设计子流程完成后，同时输出两个文件：
1. `swagger.json`：标准版（有 `$ref` 和 `allOf`），用于契约评审和开发
2. `swagger-yapi.json`：展开版（无 `allOf`），用于导入 YApi

两个文件均输出到项目根目录。

## 展开规则

将标准 Swagger JSON 中所有 `allOf` + `BaseResponse` 的响应 schema 展开为单一 object：

### 标准版（allOf 形式）

```json
{
  "schema": {
    "allOf": [
      {"$ref": "#/definitions/BaseResponse"},
      {
        "type": "object",
        "properties": {
          "data": {"$ref": "#/definitions/Paginated_Article"}
        }
      }
    ]
  }
}
```

### 展开版（YApi 兼容）

```json
{
  "schema": {
    "type": "object",
    "required": ["code", "msg", "timestamp", "data"],
    "properties": {
      "code": {"type": "integer", "example": 0, "description": "业务状态码，0表示成功"},
      "msg": {"type": "string", "example": "Success", "description": "提示信息"},
      "timestamp": {"type": "integer", "description": "响应时间戳"},
      "data": {"$ref": "#/definitions/Paginated_Article"}
    }
  }
}
```

## 展开逻辑

对 `paths` 下每个操作的 `responses.*.schema` 执行：

1. 检查是否存在 `allOf` 且 `allOf[0].$ref === "#/definitions/BaseResponse"`
2. 若匹配：
   - 取 `definitions.BaseResponse` 的完整结构作为基础
   - 取 `allOf[1].properties.data` 作为 data 字段
   - 合并为一个平铺的 object schema（无 allOf）
   - 合并 `required` 数组
3. 若不匹配：保持原样

## 额外标记

在 YApi 版的 `info.description` 末尾追加说明：

```
【YApi 导入专用】本文件由标准 swagger.json 展开生成，契约与评审以 swagger.json 为准。
```

## AI 直接生成 vs 脚本生成

- **推荐方式**：AI 在生成标准版 swagger.json 后，按上述规则直接生成 swagger-yapi.json，不依赖外部脚本
- **备用方式**：若项目中已有 `ai-coding/skills/backend-api-design/scripts/expand-swagger-for-yapi.mjs`，也可通过 `node` 执行该脚本生成（需要 swagger.json 先放到 `docs/` 目录）
