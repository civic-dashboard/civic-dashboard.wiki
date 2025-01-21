# Overview
![Diagram](assets/civic-dashboard.svg)

## Project Contents
### Services
- [`data-fetcher`](https://github.com/civic-dashboard/civic-dashboard/blob/main/services/data-fetcher/README.md)
- [`data-store`](https://github.com/civic-dashboard/civic-dashboard/blob/main/services/data-store/README.md)
- [`sync-elastic`](https://github.com/civic-dashboard/civic-dashboard/blob/main/services/sync-elastic/README.md)
### Build Infrastructure
- [CI/CD Pipeline](https://github.com/civic-dashboard/civic-dashboard/blob/main/.github/workflows/README.md)
- [Helm Chart](https://github.com/civic-dashboard/civic-dashboard/blob/main/civic-dashboard/README.md)

## What is this?
This is an evolving implementation of a what could be the backend for the Civic Dashboard project. It currently contains the following components:

- ElasticSearch
- Kibana
- PostgreSQL
- PgAdmin

All bundled neatly together in a helm chart so that any developer can deploy and run it from their machine with little hassle.

## Why?
1. Because it's fun
2. Because it allows for all teams to get a somewhat exact snapshot of the entire system as it would be deployed to some cloud resource.

## How do I use this?
Read the [how-to](HowTo) page to learn how to use and test the different services that currently exist.

## How does this deployment work?
