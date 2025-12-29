# 📊 Monitoring & Alerting Lab (Prometheus + Alertmanager)

Учебный проект, демонстрирующий настройку полноценной системы **мониторинга и алертинга** с использованием **Prometheus, Alertmanager, Grafana и Docker Compose**.

Проект создан для практического понимания:
- зачем нужны алерты;
- как избежать алерт-шума;
- как настраивать критичные и полезные уведомления;
- как выглядит полный жизненный цикл алерта в production-подобной среде.

## 🧱 Архитектура

В проекте используется следующая связка сервисов:

- **Prometheus** — сбор и хранение метрик, вычисление alert rules  
- **Alertmanager** — маршрутизация, группировка и отправка алертов  
- **Grafana** — визуализация метрик  
- **Node Exporter** — метрики хоста  
- **NGINX** — тестируемый сервис  
- **Blackbox Exporter** — проверка доступности сервиса извне  
- **Telegram** — канал оповещений
```
Prometheus → Alert Rules → Alertmanager → Telegram
↘ Grafana (дашборды)
```


## 🎯 Цели проекта

- Научиться **грамотно настраивать алерты**, а не создавать алерт-спам  
- Реализовать принцип: **5 полезных алертов вместо 100 бесполезных**  
- Понять роль Alertmanager и его ключевые возможности  
- Проверить алерты в реальных сценариях отказа сервиса  

## 📁 Структура проекта

```
├── docker-compose.yml
├── prometheus/
│ ├── prometheus.yml
│ └── rules/	
│       └── alerts.yml
├── alertmanager/
│ └── alertmanager.yml
├── blackbox/
│ └── blackbox.yml
└── README.md
```

## 🚀 Запуск проекта

### Требования
- Docker
- Docker Compose

### Запуск
```
docker-compose up -d

Доступные сервисы
Сервис	URL
Prometheus	http://localhost:9090
Alertmanager	http://localhost:9093
Grafana	http://localhost:3000
NGINX	http://localhost:8080
```

## 🚨 Реализованные алерты

В проекте реализовано **5 ключевых алертов**, которые считаются минимальным набором для production:

| Алерт                | Severity | Описание                     |
| -------------------- | -------- | ---------------------------- |
| TargetDown           | critical | Отсутствие метрик от таргета |
| NginxDown (Blackbox) | critical | Недоступность NGINX извне    |
| DiskAlmostFull       | critical | Свободно менее 10% диска     |
| HighCPUUsage         | warning  | Повышенная загрузка CPU      |
| PrometheusDown       | critical | Недоступность Prometheus     |

Все алерты:

- имеют `for` (anti-flap);
    
- содержат `severity`;
    
- снабжены понятными `annotations`.
    

## 📬 Alertmanager и Telegram

Alertmanager настроен на:

- группировку алертов;
    
- фильтрацию по severity;
    
- защиту от спама;
    
- отправку уведомлений в **Telegram**.
    

Используется Telegram-бот, созданный через `@BotFather`.

## 🧪 Тестирование алертов

Для проверки работоспособности алертинга выполнялись следующие действия:

`docker stop nginx`

Результат:

- срабатывание **critical-алерта** `NginxDown`;
    
- получение уведомления в Telegram;
    
- оперативное понимание, что сервис недоступен.

<img width="691" height="661" alt="image" src="https://github.com/user-attachments/assets/cebde8fe-3733-4140-9196-57217f9575fc" />

<img width="437" height="202" alt="image" src="https://github.com/user-attachments/assets/821ba99b-af47-4e9c-93e8-e7afa7bc8047" />

После восстановления сервиса

- получено **resolve-уведомление** о восстановлении сервиса.

<img width="685" height="486" alt="image" src="https://github.com/user-attachments/assets/6639cc13-03c2-490f-8175-79aa1c2db050" />

<img width="490" height="207" alt="image" src="https://github.com/user-attachments/assets/564bb9ca-7f15-4f8b-844e-08fa05db7c85" />

## 🧠 Выводы

В ходе проекта:

- освоен практический алертинг без алерт-шума;
    
- изучен Alertmanager и его ключевые возможности;
    
- пройден полный цикл алерта: **firing → notification → resolve**;
    
- получено понимание, как алерты помогают быстро реагировать на инциденты в реальной среде.
    

Проект имитирует production-подход к мониторингу и может быть использован как **часть DevOps-портфеля**.

## 📌 Стек технологий

- Prometheus
    
- Alertmanager
    
- Grafana
    
- Docker / Docker Compose
    
- NGINX
    
- Blackbox Exporter
    
- Telegram Bot API
