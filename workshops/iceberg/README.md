# Apache Iceberg Hands-on Workshop

Diese Umgebung ist fuer die Community-of-Practice-Uebung zu Apache Iceberg gedacht. Sie basiert auf dem offiziellen Iceberg-Spark-Quickstart mit Spark, einem REST Catalog und MinIO als S3-kompatiblem Object Store.

## Voraussetzungen

- Docker Desktop oder Docker Engine
- Docker Compose v2
- 6-8 GB freier RAM
- freie lokale Ports: `8888`, `8080`, `8181`, `9000`, `9001`, `10000`, `10001`

## Start

Im Verzeichnis `workshops/iceberg` ausfuehren:

```bash
docker compose up
```

Beim ersten Start werden die Images geladen. Das kann einige Minuten dauern.

Danach im Browser oeffnen:

- Jupyter Notebook: http://localhost:8888
- MinIO Console: http://localhost:9001
- Spark UI: http://localhost:8080
- Iceberg REST Catalog: http://localhost:8181

MinIO Login:

- User: `admin`
- Passwort: `password`

## Notebooks

Es gibt zwei Notebooks:

```text
notebooks/iceberg_hands_on.ipynb
```

Das ist die stabile Basisuebung. Sie nutzt einen lokalen Iceberg-Hadoop-Catalog unter `file:///home/iceberg/local-warehouse`. Diese Uebung ist fuer den Hauptteil empfohlen und fuehrt durch:

1. Namespace und Iceberg-Tabelle erstellen
2. Daten aus `data/air_quality_seed.csv` laden
3. Snapshots ansehen
4. zweite Tabellenversion erzeugen
5. Time Travel testen
6. Schema Evolution durchfuehren
7. Iceberg-Metadaten untersuchen
8. optional Rollback ausfuehren

```text
notebooks/iceberg_catalog_minio_advanced.ipynb
```

Das ist ein Advanced-Notebook fuer REST Catalog + MinIO. Es zeigt, dass der Catalog die Tabelle verwaltet und MinIO die Iceberg-Metadaten und Datenfiles speichert. Es ist als Architektur-/Betriebsdemo gedacht, nicht als Ersatz fuer die stabile Basisuebung.

## Spark SQL Alternative

Wer statt Notebook direkt Spark SQL nutzen will:

```bash
docker exec -it iceberg-workshop-spark spark-sql
```

Nuetzliche SQL-Kommandos:

```sql
SHOW CATALOGS;
SHOW NAMESPACES IN demo;
SHOW TABLES IN demo.cop;
SELECT * FROM demo.cop.air_quality;
SELECT * FROM demo.cop.air_quality.snapshots;
```

## Stop

Container stoppen:

```bash
docker compose down
```

Container stoppen und lokale Workshop-Daten entfernen:

```bash
docker compose down -v
rm -rf warehouse
```

Auf Windows PowerShell:

```powershell
docker compose down -v
Remove-Item -Recurse -Force warehouse
```

## Troubleshooting

### Port ist bereits belegt

Wenn zum Beispiel `8888` schon belegt ist, in `docker-compose.yml` die linke Seite des Port-Mappings aendern:

```yaml
ports:
  - "8890:8888"
```

Danach Jupyter ueber http://localhost:8890 oeffnen.

### Notebook verbindet nicht

Kurz warten, bis Spark und Jupyter vollstaendig gestartet sind. In den Logs sollte ein Jupyter-Link sichtbar sein:

```bash
docker compose logs spark-iceberg
```

### MinIO Bucket fehlt

Der `mc`-Container legt den Bucket `warehouse` automatisch an. Falls er nicht vorhanden ist:

```bash
docker compose restart mc
```

### Neu starten mit sauberem Zustand

```bash
docker compose down -v
rm -rf warehouse
docker compose up
```

## Moderationsvorschlag

Die Uebung sollte nicht als Spark-Schulung wirken. Spark ist hier nur das Werkzeug, um Iceberg sichtbar zu machen.

Nach jeder Etappe kurz stoppen:

- Nach dem ersten Insert: Was unterscheidet die Tabelle von einer Sammlung Parquet-Dateien?
- Nach den Snapshots: Warum ist Tabellenhistorie wertvoll?
- Nach Time Travel: Wo brauchen wir reproduzierbare Datenstaende?
- Nach Schema Evolution: Welche heutigen Pain Points wuerde das entschaerfen?
- Nach den Metadatentabellen: Welche Rolle spielen Metadaten fuer Performance und Betrieb?

## Quellen

- Apache Iceberg: https://iceberg.apache.org/
- Spark and Iceberg Quickstart: https://iceberg.apache.org/spark-quickstart/
- Apache Iceberg Docs: https://iceberg.apache.org/docs/latest/
