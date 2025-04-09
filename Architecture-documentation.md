# Introduction 🚀

This wiki provides a structured overview of the system architecture behind [**data.norge.no**](https://data.norge.no/en) — a national data catalog designed to support the sharing and discovery of public sector data in Norway — as well as adjacent or supporting systems. 

The architecture consists of the following subsystems:

* 📝 Registration – For registering and maintaining metadata.
* 🔄 Harvesting – For ingesting and enriching metadata.
* 🌐 Portal – For searching and browsing metadata.
* 📏 Metadata Quality – For computing scores on metadata about datasets.
* 🧑‍💼 IAM (Identity & Access Management) – For authentication and authorization.

[![System context diagram](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/system.svg)](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/system.svg)

And supports the following resource types and standards:

* [Dataset and Data Service](https://data.norge.no/specification/dcat-ap-no) 
* [Service](https://data.norge.no/specification/cpsv-ap-no)
* [Concept](https://data.norge.no/specification/skos-ap-no-begrep)
* [Information model](https://data.norge.no/specification/modelldcat-ap-no)

and a standard for [Dataset Quality](https://data.norge.no/specification/dqv-ap-no)

> 💡 **Tip:** Click on the images to get a full view of the diagrams. In the full view, every container (deployable unit) is also clickable and will redirect you to the actual repository on GitHub.

## 📝 Registration

**Registration** is a system for registering and maintaining metadata, intended for organizations that do not have their own systems or data catalog. Employees within these organizations use **Registration** to create and manage metadata for datasets, data services, services, and concepts.

The resulting data catalogs are treated like any other external catalog and are harvested through the same harvesting process.

[![Registration container diagram](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/registration.svg)](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/registration.svg)

## 🔄 Harvesting

**Harvesting** is a system for ingesting from data catalogs. These catalogs can either be external, from organizations that maintain their own catalogs, or internal, from catalogs created using the **Registration** system.

**Harvesting** supports various resource types, including datasets, data services, services, events, concepts, and information models. It consumes metadata in RDF format, enriches the content, and transforms it into formats that are better suited for frontend applications and search indexing.

[![Harvesting container diagram](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/harvesting.svg)](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/harvesting.svg)

## 🌐 Portal

**Portal** is a system for searching and browsing metadata related to datasets, data services, services, events, concepts, and information models. It consumes metadata from **Harvesting** and builds various indexes and databases to support:

* Full-text search
* Semantic search (e.g., using RAG)
* SPARQL queries
* And more advanced discovery features

**Portal** also integrates metadata quality scores from the **Metadata Quality** system to help users assess the quality of the information they are viewing.

[![Portal container diagram](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/portal.svg)](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/portal.svg)

## 📏 Metadata Quality

**Metadata Quality** is a system for computing quality scores on metadata about datasets. It consumes metadata on datasets from **Harvesting** and evaluates them based on predefined criteria to produce a quality score.

This score is then used by the **Portal** to present an indication of metadata quality to end users.

[![Metadata Quality container diagram](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/quality.svg)](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/quality.svg)

## 🧑‍💼 Identity & Access Management (IAM)

**IAM** is a system for handling authentication and authorization across the platform. It integrates with multiple identity providers and supports the OpenID Connect protocol to enable secure and flexible user access.

**IAM** ensures that users are properly authenticated and that access to features or data is controlled based on roles and permissions.

[![Identity and Access Management container diagram](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/iam.svg)](https://raw.githubusercontent.com/Informasjonsforvaltning/architecture-documentation/refs/heads/main/generated/iam.svg)