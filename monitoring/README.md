# ПЗ 14 — мониторинг

Основной вариант рассчитан на Linux-ВМ. Запуск: docker compose up -d.
Для локального стенда Docker Desktop: docker compose -f compose.desktop.yml up -d.
В этом варианте Prometheus доступен на 127.0.0.1:19090, Grafana на 127.0.0.1:13000.
Импортируйте dashboard.json и выберите источник Prometheus.
Для остановки используйте docker compose down с тем же файлом. Именованные тома сохраняются.
