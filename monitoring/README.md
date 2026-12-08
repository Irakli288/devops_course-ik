# Мониторинг VM devops-vm (ПР № 14)

Prometheus, Grafana, Node Exporter и cAdvisor в Docker Compose. Все службы слушают только
127.0.0.1 VM (`network_mode: host`), снаружи доступ только через SSH-туннель.

| Файл | Назначение |
|------|------------|
| `compose.yml` | Пять служб: prometheus, grafana, node-exporter, cadvisor, учебный контейнер demo |
| `prometheus.yml` | Опрос раз в 15 с: prometheus (9090), node (9100), cadvisor (18080); хранение 7 сут / 1 ГБ |
| `datasources.yml` | Источник Prometheus для Grafana (provisioning, uid `prometheus-lab`) |
| `dashboard.json` | Дашборд «DevOps VM — Kekelashvili»: VM CPU, VM RAM, Container CPU, Container RAM, Targets (+ факультативный индикатор отказа cAdvisor) |

## Запуск (на VM)

```bash
mkdir -p ~/monitoring && cd ~/monitoring
# скопировать compose.yml, prometheus.yml, datasources.yml
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
curl --fail http://127.0.0.1:9090/-/ready
```

## Доступ с управляющего узла

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.101
```

Prometheus: http://127.0.0.1:9090, Grafana: http://127.0.0.1:3000. При первом входе (admin / admin)
Grafana требует сменить пароль; пароль в репозиторий не сохраняется.

Дашборд импортируется через Dashboards → New → Import → `dashboard.json`
(источник с uid `prometheus-lab` создаётся автоматически из `datasources.yml`).

## Остановка

```bash
sudo docker compose down      # контейнеры удаляются, тома с данными сохраняются
# sudo docker compose down -v # удалит и тома: история метрик и база Grafana будут потеряны
```

Образ Node Exporter взят из Docker Hub (`prom/node-exporter:v1.10.2`, тот же проект и версия,
что `quay.io/prometheus/node-exporter:v1.10.2`): реестр quay.io со стенда недоступен.
