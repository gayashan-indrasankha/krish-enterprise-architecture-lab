# Order lab - IS3221 Part 2

The final implementation is Stage 4, the transactional outbox. It uses the course starter services and the local FX rate service from Part 1. The lab exercises were completed through synchronous HTTP, Redis cache-aside, direct Kafka publishing, and transactional outbox publishing.

| Component | Local address | Purpose |
| --- | --- | --- |
| FX rate service | `http://localhost:4000` | Simulated exchange rates |
| Order service | `http://localhost:3000` | Accepts and prices orders, records order status and outbox events |
| Inventory service | `http://localhost:3001` | Reserves stock and publishes outcomes |
| PostgreSQL | `localhost:5432` | Separate `orders` and `inventory` databases |
| Redis | `localhost:6379` | FX cache |
| Kafka | `localhost:9092` | Order and inventory events |

## Run the local lab

Use Git Bash on Windows. Open separate terminals for the services. From the repository root:

```bash
cd order-lab
docker compose up -d --wait
(cd inventory-service && npm ci)
(cd order-service && npm ci)
printf 'FX_API_URL=http://localhost:4000\n' > order-service/.env
```

Start the FX API in a separate terminal (from the repository root):

```bash
cd fx-rate-service
npm ci
npm run dev
```

Start inventory in a second terminal:

```bash
cd order-lab/inventory-service
npm run start:dev
```

Start orders in a third terminal:

```bash
cd order-lab/order-service
npm run start:dev
```

## Exercise the final stage

In another terminal, from the repository root:

```bash
cd order-lab
curl -s localhost:3001/stock
curl -s -X POST localhost:3000/orders -H 'content-type: application/json' \
  -d '{"sku":"TSHIRT-001","quantity":1,"currency":"EUR"}'
curl -s 'localhost:3000/orders?limit=5'
curl -s localhost:3000/outbox/stats
```

A new order returns HTTP 202 with a PENDING status. Poll its `next` URL for the final stock decision. To benchmark the current stage, wait for any prior orders to finish processing, then reset the lab stock and run the supplied load generator:

```bash
curl -s -X POST localhost:3001/stock/reset
node scripts/load.mjs
```

During a Kafka outage, accepted orders and their outbox rows remain in PostgreSQL. After restarting the broker, the relay publishes the waiting rows. The inventory service handles repeated messages idempotently using the order ID.

The recorded measurements are in [evidence/](evidence/). The six-page [assignment report](../output/pdf/IS3221-A3-23020377.pdf) includes the results, screenshots, reasoning answers, ADR, and Part 1 GitOps explanation. The live AWS deployment was not required for the local experiments.
