# Catalog View API

This application provides a read-only API that organizations use to fetch their own catalog from the registration
solution. Through it you can retrieve all information about the resources your organization has registered there,
including internal, unpublished data. Currently only the **concept catalog** is supported.

The API is protected with [Maskinporten](https://samarbeid.digdir.no/maskinporten/maskinporten/25).

For a broader understanding of the system’s context, refer to
the [architecture documentation](https://github.com/Informasjonsforvaltning/architecture-documentation) wiki. For more
specific context on this application, see the **Registration** subsystem section.

## Data gathered

The application does not own any data itself. It reads from the databases of two other services in the registration
solution and builds a combined, read-optimized view:

| Source                                         | Data read                                                                                                                                                     |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **concept-catalog** (PostgreSQL)               | All concepts, published and unpublished, every version: terms, definitions, notes, examples, relations, validity period, contact point, change log, and so on |
| **catalog-admin-service** (PostgreSQL)         | Per-catalog configuration: code lists, domain (subject area) code list, internal field definitions and catalog users                                         |

Every concept is mapped into the external model described in [`openapi.yaml`](openapi.yaml). In the process, the
application:

- resolves references to code lists, internal fields and users using data from the admin service, so that
  domain codes, internal fields and the assigned user come back with labels, names and e-mail addresses
  instead of bare IDs
- builds full URIs for internal concept references (`internalSeeAlso`, `internalReplacedBy`,
  `internalConceptRelations`) from `CONCEPT_CATALOG_BASE_URI`
- drops empty values

**Personal data:** the result includes names and e-mail addresses of catalog users (assigned user and user-type
internal fields), and whoever is recorded in `createdBy` and `lastChangedBy`.

### Synchronization

A scheduled job (`ElasticUpdater`) runs **every hour at minute 45**. It reads all concepts and admin data, maps them,
writes them to the Elasticsearch index `catalog-view-concepts`, and deletes documents that no longer exist in the
source. As a result, **the API can lag up to about an hour** behind changes in the registration solution.

```mermaid
flowchart LR
    CC[(concept-catalog DB)] --> U[ElasticUpdater<br/>hourly at :45]
    AS[(catalog-admin-service DB)] --> U
    U --> ES[(Elasticsearch<br/>catalog-view-concepts)]
    ES --> API[REST API]
    API -->|Maskinporten token| C[Organization's client]
```

## How the data is made available

All requests are answered from the Elasticsearch index, never directly from the source databases.

### Endpoints

| Method | Path                                    | Description                                       |
|--------|-----------------------------------------|---------------------------------------------------|
| GET    | `/catalogs/{catalogId}/concepts`        | All concepts in the catalog                       |
| GET    | `/catalogs/{catalogId}/concepts/{id}`   | A single concept; `404` if it is not in the catalog |
| GET    | `/ping`, `/ready`                       | Health checks (no authentication)                 |

Query parameters for the list endpoint:

- `changedAfter`: only concepts changed at or after this time, in ISO 8601 format
  (for example `2024-01-31T12:00:00.000+01:00`). Remember to URL-encode `+` as `%2B`.
- `domainCodes`: only concepts that have at least one of the given domain code IDs (repeat the parameter or separate
  values with commas)

The two filters can be combined. The list endpoint has no pagination, so it returns the whole catalog in one response
(compressed with gzip if the client sends `Accept-Encoding: gzip`).

See [`openapi.yaml`](openapi.yaml) for the full response schema.

### Access control

1. The caller gets a Maskinporten access token with the scope set in `MASKINPORTEN_SCOPE`.
2. The `catalogId` in the path is the organization number of the catalog owner. The token's `consumer` claim must
   match it, so **an organization can only read its own catalog**.

### Example

```sh
curl -H "Authorization: Bearer $TOKEN" \
     -H "Accept-Encoding: gzip" --compressed \
     "https://catalog-view.api.fellesdatakatalog.digdir.no/catalogs/123456789/concepts?changedAfter=2024-01-01T00:00:00.000%2B01:00"
```

## Getting Started

These instructions will give you a copy of the project up and running on your local machine for development and testing
purposes.

### Prerequisites

Ensure you have the following installed:

- Java 21
- Maven
- Docker

### Running locally

Clone the repository:

```sh
git clone https://github.com/Informasjonsforvaltning/catalog-view-api.git
cd catalog-view-api
```

Start the two PostgreSQL databases and Elasticsearch, then the application (either through your IDE using the
`develop` profile, or with the CLI):

```sh
docker compose up -d
CONCEPT_CATALOG_BASE_URI=http://localhost:8080 mvn spring-boot:run -Dspring-boot.run.profiles=develop
```

The databases start empty. Add data to the `concepts` table in `concept_catalog` (port 5432) and to the admin
tables in `catalog_admin_service` (port 5433), then wait for the next sync at minute 45.

### Configuration

| Variable                                                        | Description                                                  |
|-----------------------------------------------------------------|--------------------------------------------------------------|
| `MASKINPORTEN_SCOPE`                                            | Scope required in the access token                           |
| `MASKINPORTEN_ISSUER`, `MASKINPORTEN_JWK`                       | Token issuer and JWK set URI (default: Maskinporten test)    |
| `CONCEPT_CATALOG_BASE_URI`                                      | Base URI used to build URIs for internal concept references  |
| `POSTGRESQL_HOST`, `POSTGRESQL_PORT`, `POSTGRESQL_USER`, `POSTGRESQL_PASSWORD` | Shared PostgreSQL connection                  |
| `POSTGRESQL_CONCEPT_DB`, `POSTGRESQL_ADMIN_DB`                  | Database names for concept-catalog and catalog-admin-service |
| `ELASTIC_HOST`, `ELASTIC_USERNAME`, `ELASTIC_PASSWORD`          | Elasticsearch connection                                     |
| `ELASTIC_SSL`, `ELASTIC_KEYSTORE_PATH`, `ELASTIC_KEYSTORE_PASSWORD` | Elasticsearch TLS (SSL is on by default)                 |
| `LOG_LEVEL`                                                     | Application log level (default `INFO`)                       |

### Running tests

```sh
mvn verify
```

### Formatting code

This project uses [ktlint](https://github.com/gantsign/ktlint-maven-plugin) to enforce a consistent code style.
To automatically fix formatting violations, run:

```sh
mvn ktlint:format
```
