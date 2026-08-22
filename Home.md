# Latent Service Fabric Wiki

Latent Service Fabric is an interface-first systems project for executing
independently deployable service capsules without assigning persistent
processes, sockets, threads, heaps, or connection pools to idle services.

> [!IMPORTANT]
> This Wiki is an explanatory and navigational resource.
> Canonical contracts, architecture decisions, policies, and implementation
> requirements live in the main repository.

## Project status

LSF is currently an architecture, contract, and API scaffold. The first
implementation milestone is a single end-to-end capsule activation that proves
dormant services do not increase process, thread, socket, or execution-cell
counts.

## Start here

- New contributor: [[Getting-Started]]
- Learning the model: [[Core-Concepts]]
- Architecture overview: [[Architecture-Map]]
- Understanding the interfaces: [[Interface-Guide]]
- Building and validating LSF: [[Development-Workflow]]
- Terminology: [[Glossary]]
- Common questions: [[FAQ]]

## Canonical repository documents

- [Repository README](https://github.com/KirilsTurkins/latent-service-fabric/blob/release/README.md)
- [Architecture index](https://github.com/KirilsTurkins/latent-service-fabric/blob/release/ARCHITECTURE.md)
- [Contribution rules](https://github.com/KirilsTurkins/latent-service-fabric/blob/release/CONTRIBUTING.md)
- [Roadmap](https://github.com/KirilsTurkins/latent-service-fabric/blob/release/docs/roadmap.md)