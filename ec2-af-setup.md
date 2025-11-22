

## Docker

- docker run -it --memory=512m --memory-swap=1g ubuntu
- 

## Setup

```
AIRFLOW_VERSION=2.9.2
PYTHON_VERSION=3.12
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"
pip install "apache-airflow[celery,async,postgres,kubernetes]==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
pip install pandas
```



## References

- SQLite ---- [af-sqlite1](https://www.youtube.com/watch?v=UyZXhEJAONs)
- PostGres ---- [PostGres16](https://www.youtube.com/watch?v=Axzfgx0bzMs) ---- [Postgres17](https://www.youtube.com/watch?v=nVIX2cAvCMY)
---- [mutliple]([postgresql_multiple.pdf](https://github.com/user-attachments/files/23690295/postgresql_multiple.pdf)


- [AirflowSystemd.pdf](https://github.com/user-attachments/files/23689314/AirflowSystemd.pdf)
- https://baotdvi.wordpress.com/2024/06/27/run-apache-airflow-with-systemd/
- https://airflow.apache.org/docs/apache-airflow/stable/start.html