# Full Cycle Immersion 20 Delivery Simulator

A delivery-route planning and tracking project built during Full Cycle Immersion 20. The web app lets users look up an origin and destination, preview the route on Google Maps, and save it through the NestJS API. It also includes a driver view for selecting a route and an admin map designed to track simulated vehicle positions.

The repository also contains a Go simulator that processes route events through Apache Kafka and calculates freight based on route distance.

## Project flow

![Animated diagram showing route planning through Next.js, NestJS, Google Maps, and MongoDB, the planned Socket.IO tracking flow, and Kafka-based freight calculation in Go](docs/project-flow.gif)

1. On `/new-route`, the Next.js app requests place suggestions and directions through the NestJS API, which calls Google Maps Platform.
2. When a route is saved, NestJS stores its endpoints, distance, duration, and directions in MongoDB through Prisma.
3. The driver view is designed to request route coordinates over Socket.IO. The NestJS gateway sends coordinates to the driver and broadcasts them to the admin view.
4. The Go simulator consumes `RouteCreated` from Kafka's `route` topic, stores the route and calculated price in MongoDB, and publishes `FreightCalculated` to the `freight` topic.

In this checkout, the tracking request emitted by the driver (`client:new-points/`) differs from the event the gateway subscribes to (`client:new-points`). The gateway also reads `directions.route`, while the API stores `directions.routes`. The NestJS API does not publish route events to Kafka, and the Go event hub parses `DeliveryStarted` without invoking its movement handler.

## Technologies and repository layout

| Directory | Role | Technologies |
| --- | --- | --- |
| [`web/`](web/) | Route planning, driver view, and admin map | Next.js, React, TypeScript, Tailwind CSS, Google Maps JavaScript API, Socket.IO Client |
| [`nest-api/`](nest-api/) | Places, directions, and routes API, plus the tracking gateway | NestJS, TypeScript, Prisma, MongoDB, Google Maps Platform, Socket.IO |
| [`go-api/`](go-api/) | Event-driven freight and delivery simulator | Go, Apache Kafka via `kafka-go`, MongoDB Go Driver |
| [`challenge-web/`](challenge-web/) | Chat exercise | Next.js, React, TypeScript, Tailwind CSS, Prisma, SQLite |
| [`challenge-nestapi/`](challenge-nestapi/) | Assets and orders API exercise | NestJS, TypeScript, Prisma, MongoDB |

Docker and Docker Compose are used for local infrastructure. The web development server uses port `3001` and expects NestJS on `localhost:3000`. Set `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` for the web app and see the [API environment template](nest-api/.env.example) for the NestJS variables. The Go simulator expects MongoDB on `localhost:27017` and a Kafka broker on `localhost:9092`.
