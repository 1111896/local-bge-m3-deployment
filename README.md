# 本地 BGE-M3 Embedding API（CPU）

加载本地 BGE-M3 模型权重并提供兼容 OpenAI 的 `POST /v1/embeddings`，返回 1024 维 dense 向量。该仓库展示本地 Embedding 部署组件，完整 MES RAG 问答与索引代码见 [MES 仓库](https://github.com/1111896/bike-assembly-mes-ai-rag)。

将模型文件放入 `models/bge-m3/`，复制 `.env.example` 为 `.env` 并设置随机 `EMBEDDING_API_KEY`，然后运行 `docker compose up --build -d`。服务默认绑定 `127.0.0.1:8001`；`/health` 仅报告模型就绪状态，`POST /v1/embeddings` 必须携带 `Authorization: Bearer <EMBEDDING_API_KEY>`。缺少密钥时服务拒绝提供向量接口。权重和 `.env` 不入库。AI 工具曾辅助代码和部署文档迭代；本地集成检查由我负责。

```sh
curl http://127.0.0.1:8001/v1/embeddings \
  -H "Authorization: Bearer $EMBEDDING_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"input":"树莓派本地向量检索"}'
```
