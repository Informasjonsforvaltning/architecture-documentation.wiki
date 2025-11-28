# Applications planned for PostgreSQL migration

## Completed Migrations

### November 2025
- **fdk-resource-service**

## Planned Migrations

### December 2025
- **service-catalog**

### 2026
- **catalog-admin-service**
- **catalog-comments-service**
- **catalog-history-service**
- **catalog-view-api**
- **concept-catalog**
- **data-service-catalog**
- **dataset-catalog**
- **fdk-concept-harvester**
- **fdk-dataservice-harvester**
- **fdk-dataset-harvester**
- **fdk-event-harvester**
- **fdk-harvest-admin**
- **fdk-informationmodel-harvester**
- **fdk-public-service-harvester**
- **organization-catalog**
- **reference-data**
- **terms-and-conditions**

# Spring Boot Database Migration from MongoDB to PostgreSQL

All the applications mentioned above is either a Spring Boot application or will be refactored as a Spring Boot application before migrating to PostgreSQL, following is a description of migrating a generic application from a MongoDB to PostgreSQL.

## Implementation

### 1. Dependencies

```xml
<!-- Relational database dependencies -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
```

### 2. Configuration

**File**: `application.yaml`
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/application_db
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
  flyway:
    enabled: true
    baseline-on-migrate: true
```

### 3. Database Migration Scripts

**File**: `resources/db.migration/V1__create_records_table.sql`
```sql
-- Create main table with JSONB column for flexible data storage
CREATE TABLE IF NOT EXISTS records (
    id VARCHAR(255) PRIMARY KEY,
    data JSONB NOT NULL,
);
```

### 4. Domain Models

The application uses two separate model types:

**Domain Model**: `model/Record.kt`
```kotlin
// Domain model for business logic
data class Record(
    val id: String,
    val title: String?,
    val description: String?,
    val contactPoint: ContactInfo?
)
```

**Database Entity**: `model/RecordEntity.kt`
```kotlin
// Database entity for persistence
@Entity
@Table(name = "records")
data class RecordEntity(
    @Id
    @Column(name = "id")
    val id: String,

    @Type(JsonType::class)
    @Column(name = "data", columnDefinition = "jsonb", nullable = false)
    val data: Record
)
```

### 5. Repository Layer

**File**: `repository/RecordRepository.kt`
```kotlin
interface RecordRepository : JpaRepository<RecordEntity, String>
```

### 6. Service Layer

**File**: `service/RecordService.kt`
```kotlin
@Service
class RecordService(
    private val repository: RecordRepository
) {
    fun save(record: Record): Record {
        val entity = RecordEntity(
            id = record.id,
            data = record
        )
        return repository.save(entity).values
    }

    fun findById(id: String): Record? {
        return repository.findById(id)
            .map { it.values }
            .orElse(null)
    }
}
```

### 7. Controller Layer

**File**: `controller/RecordController.kt`
```kotlin
// Controller layer should be unchanged
@RestController
@RequestMapping("/api/records")
class RecordController(
    private val recordService: RecordService
) {
    @GetMapping("/{id}")
    fun getRecord(@PathVariable id: String): ResponseEntity<Record> {
        val record = recordService.findById(id)
        return record?.let { ResponseEntity.ok(it) }
            ?: ResponseEntity.notFound().build()
    }
    
    @PostMapping
    fun createRecord(@RequestBody record: Record): ResponseEntity<Record> {
        val saved = recordService.save(record)
        return ResponseEntity.ok(saved)
    }
}
```

---

## Key Architecture Decisions

### Separation of Domain and Persistence Models

The application uses two distinct model types:
- **Domain Model (`Record`)**: Used by business logic and API layer
- **Entity Model (`RecordEntity`)**: Used by persistence layer with JPA annotations

This separation allows the API to remain stable while database schema evolves.

### JSONB Column for Flexibility

The `data` JSONB column stores the complete domain model, providing:
- Schema flexibility similar to document databases
- Full ACID transaction support from PostgreSQL
- Efficient querying with GIN indexes

### Entity Conversion Pattern

The service layer handles conversion between domain and entity models:
- `save()`: Domain → Entity → Database
- `findById()`: Database → Entity → Domain

This keeps controllers clean and maintains separation of concerns.

---

## Migration Checklist

When performing a similar migration:

- Update dependencies (add JPA, PostgreSQL, Flyway)
- Create database schema with Flyway migration
- Create database entity classes with JPA annotations
- Implement JPA repositories
- Update service layer with entity conversion logic
- Add custom JSON formatters for JSONB columns
- Update application configuration (datasource, JPA, Flyway)
- Update deployment configuration (environment variables, secrets)
- Update tests with Testcontainers PostgreSQL
- Add database indexes for performance
- Run data migration scripts (ETL process)

# ETL for migrating from MongoDB to PostgreSQL

Following is a description of the ETL (Extract, Transform, Load) process for migrating a generic database from MongoDB to PostgreSQL.

## Overview

The ETL process consists of three main phases:

1. **Extract**: Retrieve data from the source database (MongoDB)
2. **Transform**: Convert the data structure to match the target schema (PostgreSQL)
3. **Load**: Insert the transformed data into the target database

## Process Flow

```
┌──────────────┐    Extract     ┌──────────────┐    Transform    ┌──────────────┐    Load    ┌──────────────┐
│   MongoDB    │ ──────────────▶│   tmp/       │ ──────────────▶ │   tmp/       │ ─────────▶ │  PostgreSQL  │
│              │                │  extracted_  │                 │ transformed_ │            │              │
│ Collection A │                │  data.json   │                 │  data.json   │            │    Table     │
│ Collection B │                └──────────────┘                 └──────────────┘            └──────────────┘
└──────────────┘
```

## Prerequisites

Install required Python dependencies:

```bash
pip install pymongo psycopg psycopg-binary
```

## Phase 1: Extract

### Purpose
Extract data from MongoDB collections and save to a local JSON file.

### Setup
Before extracting, establish a connection to the MongoDB instance.

### Script Example

```python
import json
from pymongo import MongoClient
import argparse

# Parse command line arguments
parser = argparse.ArgumentParser()
parser.add_argument('-o', '--outputdirectory', 
                    help="the path to the directory of the output files",
                    required=True)
args = parser.parse_args()

# Connect to MongoDB
connection = MongoClient(
    f"""mongodb://{input("Username: ")}:{input("Password: ")}@localhost:27017?authSource=admin&replicaSet={input("Replicaset: ")}&directConnection=true""")

# Select database
db = connection["sourceDatabaseName"]

# Extract from multiple collections if needed
collection_a = list(db.collectionA.find())
collection_b = list(db.collectionB.find())

# Combine data from multiple sources
combined_data = collection_a + collection_b

# Write to JSON file
with open(args.outputdirectory + 'extracted_data.json', 'w', encoding="utf-8") as outfile:
    json.dump(combined_data, outfile, ensure_ascii=False, indent=4)
```

### Running Extract

```bash
make extract
# Enter credentials when prompted:
# - MongoDB username
# - MongoDB password
# - Replicaset name
```

### Output
Creates: `tmp/extracted_data.json`

---

## Phase 2: Transform

### Purpose
Transform MongoDB document structure to match PostgreSQL table schema.

### Transformation Logic

Common transformations include:
- **Field renaming**: MongoDB `_id` → PostgreSQL `id`
- **Data preservation**: Store remaining fields as JSONB

### Script Example

```python
import json
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-o', '--outputdirectory', 
                    help="the path to the directory of the output files", 
                    required=True)
args = parser.parse_args()


def openfile(file_name):
    with open(file_name) as json_file:
        return json.load(json_file)


def transform_documents(extracted_data):
    """
    Transform MongoDB documents to PostgreSQL format.

    Example mapping:
    - "_id" → "id"
    - All other fields → "data" (JSONB column)
    """
    result = []

    for document in extracted_data:

        # Extract specific fields to columns
        transformed_document = {
            "id": document.get("_id"),
            "data": {}
        }

        # Remaining fields stored as JSONB
        excluded_fields = {"_id", "_class"}
        for key, value in document.items():
            if key not in excluded_fields:
                transformed_document["data"][key] = value

        result.append(transformed_document)

    # Write transformed data
    with open(args.outputdirectory + 'transformed_data.json', 'w', encoding="utf-8") as outfile:
        json.dump(result, outfile, ensure_ascii=False, indent=4)


# Execute transformation
transform_documents(openfile(args.outputdirectory + "extracted_data.json"))
```

### Running Transform

```bash
make transform
# No user input required - reads from tmp/extracted_data.json
```

### Output
Creates: `tmp/transformed_data.json`

---

## Phase 3: Load

### Purpose
Insert transformed data into PostgreSQL database using UPSERT logic.

### Setup
Before loading, establish a connection to the PostgreSQL instance.

### Script Example

```python
import json
import psycopg
from psycopg import sql
from psycopg.types.json import Jsonb
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-o', '--outputdirectory', 
                    help="the path to the directory of the output files", 
                    required=True)
args = parser.parse_args()

# Get PostgreSQL credentials
username = input("Username: ")
password = input("Password: ")
database = input("Database: ")

# Connection via cloudsql-proxy on localhost:5432
connection_string = f"postgresql://{username}:{password}@localhost:5432/{database}"


def openfile(file_name):
    with open(file_name) as json_file:
        return json.load(json_file)


def load_database(transformed_data):
    if len(transformed_data) == 0:
        print("No records to load.")
        return
    
    print(f"---\nStarting to load {len(transformed_data)} records...")
    
    with psycopg.connect(connection_string) as conn:
        with conn.cursor() as cur:
            inserted_count = 0
            
            for record in transformed_data:
                try:
                    # UPSERT: Insert or update on conflict
                    cur.execute(
                        """
                        INSERT INTO target_table (id, data)
                        VALUES (%s, %s)
                        ON CONFLICT (id) DO UPDATE SET
                            data = EXCLUDED.data
                        """,
                        (
                            record["id"],
                            Jsonb(record["data"])
                        )
                    )
                    inserted_count += 1
                except Exception as e:
                    print(f"Error inserting record {record.get('id')}: {e}")
                    raise
            
            conn.commit()
            print(f"Successfully loaded {inserted_count}/{len(transformed_data)} records.")


# Execute load
load_database(openfile(args.outputdirectory + "transformed_data.json"))
```

### Running Load

```bash
make load
# Enter credentials when prompted:
# - PostgreSQL username
# - PostgreSQL password
# - Database name
```

### Output
Data inserted into PostgreSQL table `target_table`

---

## Complete Step-by-Step Process

### 1. Start MongoDB proxy

### 2. Extract
```bash
make extract
# Provide: username, password, replicaset
```

### 3. Stop MongoDB Proxy

### 4. Transform
```bash
make transform
```

### 5. Start PostgreSQL Proxy

### 6. Load
```bash
make load
# Provide: username, password, database
```

### 7. Stop PostgreSQL proxy

### 8. Optional cleanup
```bash
make clean
```

---

## Running All Steps Together

If all proxies and credentials are managed separately:

```bash
make all
# Runs extract → transform → load sequentially
```

---

## Makefile Structure

The ETL process is orchestrated using a Makefile:

```makefile
.PHONY: all extract transform load clean

all: extract transform load

extract:
	@echo "Extracting...."
	@python3 ./extract.py -o ./tmp/

transform:
	@echo "Transforming...."
	@python3 ./transform.py -o ./tmp/

load:
	@echo "Loading...."
	@python3 ./load.py -o ./tmp/

clean:
	@echo "Cleaning tmp/"
	@for item in ./tmp/* ./tmp/.*; do \
	  name=$$(basename $$item); \
	  if [ "$$name" != "." ] && [ "$$name" != ".." ] && [ "$$name" != ".keep" ]; then \
	    rm -rf "$$item"; \
	  fi; \
	done
```

---

## Data Mapping Summary

| MongoDB | PostgreSQL | Notes |
|---------|------------|-------|
| `_id` | `id` | Primary key |
| Other fields | `data` | JSONB column |

---

## Key Considerations

### UPSERT Logic
The load script uses `ON CONFLICT ... DO UPDATE` to handle existing records. This allows the ETL to be re-run safely without creating duplicates.

### JSONB Storage
Fields that don't map directly to columns are preserved in a `data` JSONB column, allowing flexible schema evolution without data loss.

### Error Handling
Each phase validates its input and provides clear error messages. The load phase will stop on errors to prevent partial data corruption.

### Temporary Files
All intermediate data is stored in `tmp/` directory:
- `extracted_data.json` - Raw MongoDB documents
- `transformed_data.json` - PostgreSQL-ready records

### Security
Credentials are requested at runtime rather than hardcoded. Use environment-specific credentials and never commit sensitive data to version control.
