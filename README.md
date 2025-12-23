# PlanQuant
JPG 図面 → Door/Window検出 →（文字優先）→ シリーズ選択 → BOM/見積

## Monorepo
- apps/web: React Viewer（酷炫UI）
- apps/api: FastAPI（Job/Entity/Quote）
- apps/worker: 非同期処理（推論/OCR/出力）
- infra: docker-compose（postgres/redis/minio）
