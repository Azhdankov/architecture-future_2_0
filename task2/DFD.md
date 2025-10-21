```mermaid
flowchart LR

%% ==== Операционные домены ====
subgraph DOM["Операционные домены"]
CO["Клинические операции"]:::dom
PHI["PHI / Медицинские записи (изолированы)"]:::dom
MDM["MDM: Клиент/Пациент + Согласия"]:::dom
BIL["Биллинг / Доходный цикл"]:::dom
FIN["Финансы и бухучёт"]:::dom
CRE["Кредитный домен (банк)"]:::dom
PAY["Финтех-платформа/платежи"]:::dom
HR["HR-домен"]:::dom
INV["Инвентарь и активы"]:::dom
PRC["Закупки и поставщики"]:::dom
AI["ИИ-сервисы (мед.данные)"]:::dom
PARM["Партнёры: Фарма"]:::dom
ELEC["Партнёры: Электроника/мед.оборудование"]:::dom
end

%% ==== Безопасность и идентификация ====
subgraph SEC["Конфиденциальность / Идентификация / Политики"]
DEID["De-ID / Токенизация / Маскирование"]:::sec
POL["Политики доступа (RBAC/ABAC, согласия)"]:::sec
end

%% ==== Платформа данных ====
subgraph PLAT["Платформа данных"]
CAMEL["Apache Camel (интеграционный слой)"]:::plat
KAFKA["Apache Kafka (события/CDC)"]:::plat
S3["S3-совместимое хранилище (лог/реплей)"]:::plat
FLINK["Apache Flink (стрим-трансформации)"]:::plat
CH["ClickHouse (serving/витрины)"]:::plat
end

%% ==== Аналитика и доступ ====
subgraph ANALYTICS["Доступ и аналитика"]
PORTAL["Портал самообслуживания (кастом)"]:::anal
SUPER["Apache Superset"]:::anal
PBI["Power BI (существующая)"]:::anal
end

%% ==== Легаси (переходный период) ====
subgraph LEGACY["Легаси / переходный период"]
DWH["DWH: SQL Server 2008 - read-only"]:::leg
end

%% ==== Потоки данных ====

%% Домены -> Camel (REST/CDC/и пр.)
CO --> CAMEL
BIL --> CAMEL
FIN --> CAMEL
CRE --> CAMEL
PAY --> CAMEL
HR --> CAMEL
INV --> CAMEL
PRC --> CAMEL
MDM --> CAMEL
PARM --> CAMEL
ELEC --> CAMEL

%% PHI проходит через де-идентификацию, затем в Camel
PHI -->|PHI| DEID
DEID -->|де-идентиф. токены/поля| CAMEL

%% Политики применяются в Camel/Flink/ClickHouse
POL --- CAMEL
POL --- FLINK
POL --- CH

%% Camel публикует в Kafka
CAMEL -->|события, CDC, команды| KAFKA

%% Долговременный лог/реплей
KAFKA -->|sink| S3

%% Стрим-трансформации и загрузка в ClickHouse
S3 --> FLINK --> CH

%% Доступ к витринам
CH --> SUPER
CH --> PORTAL
PBI -->|Direct Query/через коннектор| CH

%% Легаси только читает или даёт CDC
DWH -->|CDC/реплика| CAMEL
DWH -->|read| PBI

class CO,PHI,MDM,BIL,FIN,CRE,PAY,HR,INV,PRC,AI,PARM,ELEC dom
class CAMEL,KAFKA,S3,FLINK,CH plat
class PORTAL,SUPER,PBI anal
class DEID,POL sec
class DWH leg
```