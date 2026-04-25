# Architecture (C4 Container Model)

## Vouchpump Core

- **Name**: Vouchpump Core
- **Description**: The core infrastructure powering the Vouchpump launchpad on Solana, handling ZK reputation proofs, token deployment, and the rug registry.
- **Type**: Web Application, API, On-Chain Programs
- **Technology**: Next.js, Node.js (Hono), PostgreSQL, Anchor (Rust), Circom/Noir
- **Deployment**: Vercel (Frontend), AWS/Railway (Backend API), Solana Mainnet

## Purpose

Vouchpump Core provides the essential systems required to verify developer reputation via Zero-Knowledge proofs, ensuring they are human and not present in the decentralized rug registry, before permitting token deployment.

## Container Diagram

```mermaid
C4Container
    title Container Diagram for Vouchpump Core

    Person(dev, "Developer", "Wants to launch a token safely")
    Person(retail, "Retail Trader", "Wants to buy safe tokens")

    System_Boundary(vouchpump, "Vouchpump Platform") {
        Container(frontend, "Frontend Web App", "Next.js, Tailwind", "Provides the launchpad interface and trading terminal")
        Container(apiGateway, "API Gateway", "Node.js, Hono", "Handles API requests, caching, and ZK proof verification")
        ContainerDb(database, "Relational Database", "PostgreSQL", "Stores off-chain analytics, cached metrics, and user profiles")
        Container(solanaPrograms, "On-Chain Programs", "Anchor, Rust", "Executes token bonding curves and reputation stamps")
        Container(zkProver, "ZK Prover Node", "Circom/Noir", "Generates and verifies ZK humanity and reputation proofs")
    }

    System_Ext(helius, "Helius RPC", "Provides fast Solana RPC and webhook events")
    System_Ext(birdEye, "BirdEye API", "Provides market data and pricing analytics")
    System_Ext(rugRegistry, "Global Rug Registry", "External or decentralized index of known malicious wallets")

    Rel(dev, frontend, "Connects wallet and submits launch request to", "HTTPS")
    Rel(retail, frontend, "Views token reputation and trades via", "HTTPS")
    
    Rel(frontend, apiGateway, "Makes API calls to", "JSON/HTTPS")
    Rel(frontend, solanaPrograms, "Submits transactions to", "RPC/Web3.js")
    
    Rel(apiGateway, database, "Reads/writes cached data from/to", "SQL")
    Rel(apiGateway, zkProver, "Requests proof verification from", "gRPC/HTTP")
    
    Rel(apiGateway, helius, "Listens to on-chain events via", "Webhooks")
    Rel(apiGateway, birdEye, "Fetches pricing data from", "REST API")
    Rel(zkProver, rugRegistry, "Checks against Merkle roots from", "P2P/REST")
    Rel(solanaPrograms, helius, "Interacts with the Solana network via", "RPC")
```

## Components

This container deploys the following key components:

- **Launchpad Interface**: Next.js UI for creating tokens.
- **Proof Verifier**: Node.js microservice handling Semaphore/Noir proofs.
- **Token Manager**: Anchor program managing the bonding curve logic.

## Interfaces

### Proof Verification API

- **Protocol**: REST
- **Description**: Verifies ZK proofs submitted by the frontend before allowing the transaction to proceed on-chain.
- **Endpoints**:
  - `POST /api/v1/verify` - Submits a ZK proof for verification.

## Dependencies

### External Systems

- **Helius RPC**: Required for high-throughput blockchain interactions and indexing.
- **BirdEye**: Required for accurate historical chart data.
- **PostgreSQL**: Required for storing non-critical application state (e.g., user preferences).

## Infrastructure

- **Deployment Config**: Dockerfiles for the API gateway and ZK prover; Vercel configurations for the frontend.
- **Scaling**: The API Gateway scales horizontally. The Database is a managed instance configured for high read throughput.
- **Resources**: High CPU allocation for the ZK Prover instances to minimize latency during verification.
