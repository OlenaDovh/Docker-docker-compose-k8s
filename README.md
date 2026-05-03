# 📦 Django + Kubernetes + HA + Monitoring

## 📌 Опис проєкту

Цей проєкт демонструє розгортання Django-додатку з використанням:

- Docker та Docker Compose
- Kubernetes
- Двох баз даних: PostgreSQL та MySQL
- Високої доступності (High Availability)
- Моніторингу (Prometheus + Grafana)
- Алертів
- Автоматичних бекапів

---

# 🧱 Архітектура

Система складається з наступних компонентів:

- Django application
- PostgreSQL (реплікація через Patroni)
- MySQL (реплікація)
- Prometheus (моніторинг)
- Grafana (візуалізація)
- PostgreSQL exporter
- MySQL exporter
- CronJob для бекапів

---

# 🐳 Частина 1: Docker

## 🔹 Dockerfile

Django працює в контейнері з підтримкою:

- Python
- Django
- psycopg2 (PostgreSQL)
- mysqlclient (MySQL)

## 🔹 Docker Compose

Запускає:

- Django
- PostgreSQL
- MySQL

```bash
docker compose up -d
```

✔ Контейнери взаємодіють через мережу  
✔ Дані зберігаються через volumes  

---

# ☸️ Частина 2: Kubernetes

## 🔹 Розгортання

```bash
kubectl apply -f .
```

Створюються:

- Deployment: Django
- StatefulSet: PostgreSQL
- StatefulSet: MySQL
- Services для всіх компонентів
- PersistentVolume / PersistentVolumeClaim

---

# ⚡ High Availability

## PostgreSQL

- Використано Patroni
- Реалізовано:
  - Master/Replica
  - Автоматичний failover

📌 Перевірка:

```bash
kubectl delete pod postgres-patroni-0 -n django-k8s
```

✔ Pod автоматично відновлюється  
✔ Кластер продовжує працювати  

---

## MySQL

- Запущено кілька pod
- Реалізовано базову відмовостійкість через Kubernetes

---

# 📊 Моніторинг

## Prometheus

Доступ:
```
http://localhost:9090
```

✔ Збирає метрики з:
- PostgreSQL exporter
- MySQL exporter

---

## Grafana

Доступ:
```
http://localhost:3000
```

✔ Дашборди містять:

- PostgreSQL status
- MySQL status
- PostgreSQL connections
- MySQL connections

---

# 🚨 Алерти

Налаштовано в Grafana:

- PostgreSQL down
- MySQL down

✔ Алерти спрацьовують при збої бази даних

---

# 💾 Бекапи

## PostgreSQL

- Використовується pg_dump
- Запускається через CronJob

```bash
kubectl get cronjobs -n django-k8s
```

## MySQL

- Використовується mysqldump

✔ Бекапи зберігаються у файлах:

- postgres_backup.sql
- mysql_backup.sql

---

# 🌐 Доступ до сервісів

| Сервіс | URL |
|--------|-----|
| Django | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

---

# 🧪 Тестування

✔ Django підключається до обох баз даних  
✔ Дані зберігаються після перезапуску  
✔ Failover працює  
✔ Метрики збираються  
✔ Алерти налаштовані  

---

# ✅ Відповідність завданню

✔ Docker + Docker Compose  
✔ Kubernetes deployment  
✔ PostgreSQL HA (Patroni)  
✔ MySQL replication  
✔ Prometheus + Grafana  
✔ Алерти  
✔ Бекапи  

---

# 🚀 Висновок

Реалізовано систему з:

- високою доступністю
- моніторингом
- автоматичними алертами
- резервним копіюванням
