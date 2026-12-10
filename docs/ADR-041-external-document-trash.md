# ADR-041 外部 API 移入回收站

已接受。新增 DELETE /api/v1/documents/{document_id}，仅允许显式授予
documents:delete 的空间绑定 PAT 调用。按文档 ID 操作，跨空间和不存在均返回 404。
复用文档生命周期服务。已在回收站的文档重复请求返回 204。
恢复及永久删除继续由管理后台提供。已有 PAT 和默认签发权限不扩大。
