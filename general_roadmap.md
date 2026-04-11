# General Roadmap

A Markdown roadmap for Iliad services.

## Goal

To build a fully automatic algorithmic trading system, capable of high-frequency trading (HFT).
Actual portfolio performance is secondary to creating the full service itself, an ecosystem of
microservices and databases interacting to verify and execute trades.
The final product, Iliad, will be able to open and close positions, monitor market conditions,
predict states, backtest new models, and run day-to-day operations.

## Order of Operations

Priority order of objectives, across applications

Done:
[x] Create Broker API - Jason

General Todos:
[] Create Trade DB (Sparta)
[] Query account status using Jason and store data in Sparta
[] Build simple Account UI (Agamemnon)
[] Create Market DB (Ilium)
[] Create Model DB (Olympus)
[] Create Model Registry (Hephaestus)
[] Create HMM Modeling Service (Apollo)
[] Build ability to create and store HMMs
[] Begin storing high-performing models, to reuse
[] Build simple Modeling UI (Minos)
[] Create Indicator Modeling Service (Cassandra)
[] Build ability to create and store indicators
[] Create Data Validation / Cleaning Service (Hestia)
  [] Connect Hestia between Market API → Market DB and Broker API → Trade DB
[] Create Feature Store (Demeter)
  [] Connect Demeter to Market DB (cleaned data in, features out)
  [] Connect Apollo and Cassandra to consume from Demeter
[] Create Event Stream / Message Service (Charon)
  [] Wire Echo → Charon → Styx as canonical log path
[] Create Logging Service (Echo)
[] Create Logging DB (Styx)
[] Create Signal & Determination Service (Clotho)
  [] Wire Clotho to consume from Apollo and Cassandra
[] Create Risk Management Service (Lachesis)
[] Create Rate Limiter / Circuit Breaker (Atropos)
[] Create Order Management System (Loom of Fate)
  [] Confirm clean handoff: Clotho → Lachesis → OMS → Atropos → Achilles
[] Create Historical Backtesting Service (Daedalus)
[] Create Paper Trading / Simulation Mode (Icarus)
  [] Validate full strategy pipeline end-to-end in simulation before live trading
[] Wire Compliance / Audit Log (Themis) and DB (Tartarus)
[] Stand up Cerberus and Medusa before any live credentials are used
[] Full E2E test run (Dionysus) before switching from paper to live

## System List

My last count was 39 services and databases needed for a full algorithm trading setup,
divided into 13 sections:

- APIs & Back End
  - Broker API (Achilles)
    - Alpaca (Jason/Argo)
  - Market API (Odysseus)
- Decision Engine
  - Signal & Determination Service (Clotho)
  - Risk Management (Lachesis)
  - Rate Limiter / Circuit Breaker (Atropos)
  - Order Management System (Loom of Fate)
- Modeling
  - Model Registry (Hephaestus)
  - HMM Modeling (Apollo)
  - Indicator Modeling (Cassandra)
- Databases & Storage
  - Caching layer (Patroclus)
  - Trade / Account DB (Sparta)
  - Market DB (Ilium)
  - Model DB (Olympus)
  - Logging DB (Styx)
  - Compliance / Audit DB (Tartarus)
  - Backup & Recovery Service (Persephone)
- Data Pipeline
  - Data Validation & Cleaning (Hestia)
  - Feature Store (Demeter)
- Simulation
  - Paper Trading / Simulation Mode (Icarus)
  - Historical Backtesting Service (Daedalus)
- Containers
  - Container Orchestration & Management (Gaia)
- Monitoring & Logging
  - Health Check / Readiness Probe (Hera)
  - Logging (Echo)
  - Alerting & Monitoring (Hermes)
  - Event Stream / Message Service (Charon)
  - Notification Delivery (Pegasus)
  - Dead Letter Queue / Retry Service (Orpheus)
- User Interfaces
  - Account UI (Trade UI) (Agamemnon)
  - Market UI (Menelaus)
  - Modeling UI (Minos)
  - Logging UI (Narcissus)
- Testing
  - End-to-End Testing (Dionysus)
- Environments & Deployments
  - CI/CD Pipeline (Prometheus)
  - Environment Management / Feature Flagging (Kronos)
  - Configuration Management (Uranus)
  - Infrastructure as Code (Atlas)
- Security & Auth
  - Auth/Secret Management (Cerberus)
  - Secrets Rotation (Medusa)
- Legal & Compliance
  - Compliance / Audit Log (Themis)

1. Broker API (Achilles) using Alpaca (Jason)
2. Market API (Odysseus)
3. Signal & Determination Service (Clotho)
4. Risk Management (Lachesis)
5. Rate Limiter / Circuit Breaker layer (Atropos)
6. Order Management System (Loom of Fate)
7. Model Registry (Hephaestus)
8. HMM Modeling (Apollo)
9. Indicator Modeling (Cassandra)
10. Caching layer (Patroclus)
11. Trade / Account DB (Sparta)
12. Market DB (Ilium)
13. Model DB (Olympus)
14. Logging DB (Styx)
15. Compliance / Audit DB (Tartarus)
16. Backup & Recovery Service (Persephone)
17. Data Validation & Cleaning (Hestia)
18. Feature Store (Demeter)
19. Paper Trading / Simulation Mode (Icarus)
20. Historical Backtesting Service (Daedalus)
21. Container Orchestration & Management (Gaia)
22. Health Check / Readiness Probe (Hera)
23. Logging (Echo)
24. Alerting & Monitoring (Hermes)
25. Event Stream / Message Service (Charon)
26. Notification Delivery (Pegasus)
27. Dead Letter Queue / Retry Service (Orpheus)
28. Account UI (Trade UI) (Agamemnon)
29. Market UI (Menelaus)
30. Modeling UI (Minos)
31. Logging UI (Narcissus)
32. End-to-End Testing (Dionysus)
33. CI/CD Pipeline (Prometheus)
34. Environment Management / Feature Flagging (Kronos)
35. Configuration Management (Uranus)
36. Infrastructure as Code (Atlas)
37. Auth/Secret Management (Cerberus)
38. Secrets Rotation (Medusa)
39. Compliance / Audit Log (Themis)

## Systems

### APIs & Back Ends

#### Broker API

Codename: Jason / Achilles

Language: TypeScript

Overview:

- General account and asset data
- Order handling

Consumes:

- Outside broker (Alpaca, Coinbase, IBKR)

Requests from:

- Circuit Breaker (Decision Engine)
- Trade UI

Emits to:

- Trade UI
- Data Cleaning (on its way to Trade DB)

Todos:
[x] Select a brokerage
  [x] Alpaca for stocks & ETFs
  [] Coinbase for crypto & derivatives
[] Scaffold out TS files
[x] Implement authenticated connection to broker
[] ~~Abstract broker layer so the underlying provider can be swapped with minimal changes~~
[x] Fetch account information
[] Handle basic API rate limiting, retries, and connection failure recovery

#### Market API

Codename: Odysseus

Language: TypeScript

Overview:

- Ticker data and derived data
- Begin with only a few tickers, expand if the system can handle it

Consumes:

- Outside broker

Requests from:

- Market UI
- Simulation services (for market data)

Emits to:

- Market UI
- Data Cleaning (on its way to Market DB)

### Decision Engine

#### Signal & Determination Service

Codename: Clotho - The Spinner

Language: Python

Overview:

- Consume HMM and Indicator
- Determine trade based on algorithm, execution logic
- Due diligence
  - Price discovery?
  - Other tests and checks
- Send any potential positions that pass to Risk Management
  - Sent through Order Management Service

Consumes:

- Simulation services
  - Regime Predictor
  - Indicator Service
- Order Management
- Market DB
  - For due diligence & price discovery

Requests from:

- Order Management

Emits to:

- Order Management

#### Risk Management

Codename: Lachesis - The Apportioner

Language: TypeScript / Python

Overview:

- Between Signal Determination and Broker API
- Pre-trade checks, make sure nothing’s changed since initial decision
- Gives go/no-go on order
- If go, pass to Rate Limiter

Consumes:

- Trade DB
  - Checks balance here to keep request amount low
    - If not recent enough, have circuit breaker query the API
  - Check if similar position exists before continuing
- Market API
  - Checks price and/or other indicators to make sure no spikes occur

Requests from:

- Order Management
  - Query status, or retry order

Emits to:

- Order Management
  - If order passes checklist, send to Rate Limiter / Circuit Breaker
  - Query status and notify on completion

#### Rate Limiter / Circuit Breaker

Codename: Atropos - The Cutter

Language: TypeScript

Overview:

- Rate Limiter or Circuit Breaker
- Keeps trading volume low enough to avoid bans, runaway orders, cascading failures
- Connects to Broker and Market APIs
- Has built-in kill switch if anything goes wrong
- Manual trigger that can be toggled for approvals

Consumes:

- Order Management
- Trade DB
  - Triple-check there isn't a similar position, multiple similar orders queued, etc.

Requests from:

- Order Management

Emits to:

- Order Management
- Broker API
  - Double-check next request(s) will keep account within acceptable rate limits
  - Execute order
- Message service
  - For success notifications, approval requests, or errors

#### Order Management System

Codename: Loom of Fate

Language: ?

Overview:

- Order Management System
- Fills gap between rate limiter approving order and Broker API filling it
- Tracks full order lifecycle, between initial pending state and order filled
- Picks up trail if a request fails
- Connects to rest of decision engine and APIs
  - Three sister services only talk to Loom directly

Consumes:

- Trade DB
  - Check if completed order is now in DB
- All three Decision Engine apps:
  - Signal Determination, Risk Management, Rate Limiter
  - Monitor individual positions/orders
    - Confirm when it leaves one service, it ends up in the next
    - Pause or remove duplicate orders

Requests from:

- Trade UI
- Simulation services
  - Sends request if simulations are positive

Emits to:

- Signal Determination Service
- Risk Management
- Rate Limiter
- Trade UI
  - Display order status

### Modeling

#### Model Registry

Codename: Hephaestus

Language: Python

Overview:

- Model Registry
  - FKA Algorithm Repository
- Storage for HMM, Indicator models
  - Different objects, but both written in Python
- Models and algorithms saved and called up for later testing or use

Consumes:

- Modeling UI
- Model DB

Requests from:

- Modeling UI
  - Grab models, create new ones
- HMM Modeling
  - Query old models
- Indicator Modeling
  - Query old indicators

Emits to:

- Model DB
- Modeling UI
- Simulation services
  - Send new models over for testing

#### HMM Modeling

Codename: Apollo

Language: Python

Overview:

- HMM Modeling (Day and intra-day)
- Determine current market regime and predict next state
- Python

Consumes:

- Market DB
- Model Registry
- Feature Store
  - Grabs inputs and variables to use when generating new models

Requests from:

- Model UI

Emits to:

- Model UI
- Model Registry

#### Indicator Modeling

Codename: Cassandra

Language: Python

Overview:

- Indicator Modeling
- Track RSI, MACD, BB
- Determine entry & exit points

Consumes:

- Market DB
- Model Registry
- Feature Store
  - Grabs inputs and variables to use when generating new models

Requests from:

- Model UI

Emits to:

- Model UI
- Model Registry

### Data Pipeline

#### Data Validation & Cleaning

Codename: Hestia

Language:

Overview:

- Clean bad/wrong/null data
- Triggered by API as new data comes in
- Data coming from Market and Broker APIs
  - Other API connections as needed

Consumes:

- Market API
- Broker API

Requests from:

- Market API
- Broker API

Emits to:

- Market DB
- Trade DB

#### Feature Store

Codename: Demeter

Language:

Overview:

- Preprocessed, versioned feature inputs for model ingestion
- Prevents differences in recomputing, model drift

Consumes:

- Market DB
  - Cleaned and cached data
- Model DB
  - Premade parameters

Requests from:

- HMM Modeling
- Indicator Modeling

Emits to:

- HMM Modeling
- Indicator Modeling
- Model DB
  - Stores favorable outputs for future use, or recovery

### Databases

#### Trade DB

Codename: Sparta

Database: PostgreSQL

Overview:

- Store account and asset data
- Legally compliant

Consumes:

- Caching service
  - Cleaned and cached data from Broker API

Requests from:

Emits to:

- Backup and Recovery

Todos:
[] Design schema for trades, model predictions, and signals
  [] Calendar events and other rarely-updated data?
[] Choose and set up a database (e.g. PostgreSQL) for transaction and reference data
[] Add redis caching layer

#### Market DB

Codename: Ilium

Database: QuestDB

Overview:

- Store high-volume OHLCV and other ticker data
- Connect to Market API

Consumes:

- Caching service
  - Cleaned and cached data from Market API

Requests from:

Emits to:

- Backup and Recovery
- HMM Modeling
- Indicator Modeling

Todos:
[] Design schema for ticker history, OHLCV data, and other high-volume entries
[] Implement data ingestion pipeline for OHLCV and any derived features (Returns, Range, etc.)
[] Choose and set up a database (e.g. QuestDB) for market data
[] Add data validation and quality checks: missing bars, stale prices, outlier returns
[] Define a data retention policy and archiving strategy for historical records
[] Add redis caching layer

#### Caching

Codename: Patroclus

System: Redis

Overview:

- Database caching layer to store data in case of errors or outages

Consumes:

- Data Cleaning
  - Data from Broker and Market APIs

Requests from:

Emits to:

- Trade DB
- Market DB
- Other databases as needed (Compliance DB next)

#### Model DB

Codename: Olympus

System: MongoDB? NoSQL? Unsure of best way to store models

Overview:

- Storing models for current and future use
- Store algorithms too?

Consumes:

- Model Registry
  - HMM and Indicator models

Requests from:

Emits to:

- Model Registry

#### Logging DB

Codename: Styx

System: PostgreSQL

Overview:

- Store as much data as possible across services
- Retain logs for how long?

Consumes:

- Event Stream

Requests from:

- Logging UI

Emits to:

- Logging UI

#### Compliance / Audit DB

Codename: Tartarus

System: PostgreSQL

Overview:

- Need to store the logs somewhere
- Legal requirement for storing compliance data?

Consumes:

- Compliance / Audit Log

Requests from:

- Compliance

Emits to:

- Compliance

#### Backup & Recovery Service

Codename: Persephone

System: Mirror existing DBs

Overview:

- Store old data in case live database goes down, or lose data
- Trade DB and Market DB for now, others later

Consumes:

- Trade DB
- Market DB

Requests from:

Emits to:

- Trade DB
- Market DB

### Simulation & Backtesting

#### Paper Trading / Simulation Mode

Codename: Icarus

Language: Python?

Overview:

- Sandbox mode that uses these services but fake order fills
  - Could also connect to Alpaca paper trading mode
- Allows both automatic and manual trading

Consumes:

- Model Registry
- Market API

Requests from:

- Modeling UI
  - Run potential trades risk-free and track what could happen
- Backtesting Service
  - Run strategy that passed backtesting

Emits to:

- Broker API
  - For trades and order status
- Order Management (Decision Engine)
  - Successful strategies are sent out for potential order
- Model UI
  - Display, create and edit strategies

#### Historical Backtesting Service

Codename: Daedalus

Language: Python

Overview:

- Runs strategy from sandbox service (or elsewhere) against Market DB data

Consumes:

- Model Registry
- Market DB
  - Market API if needing more recent data

Requests from:

- Modeling UI

Emits to:

- Paper Trading / Simulation
  - If strategy passes backtesting, continue to next step
- Modeling UI
  - Display, create and edit strategies

### Containers

#### Container Orchestration & Management

Codename: Gaia

Language: k8s?

Overview:

- Docker and k8s, or another orchestrator
- Other CNCF products as needed

Consumes:

Requests from:

- CI/CD Pipeline
  - Gets trigger to update pods and containers with new versions

Emits to:

- All containerized apps
  - Every service and UI

### Environments & Deployment

#### CI/CD Pipeline

Codename: Prometheus

Language:

Overview:

- Moving versions from local to test, beta, prod environments
- Need pipelines to trigger on code pushes and pull requests

Consumes:

- All apps that have some kind of version control
  - Triggers pipeline based on branch or pull request

Requests from:

Emits to:

- All apps (as part of their deployment)
- Environment Management
  - Get env variables
- Configuration Management
  - Get standard configs for service being built

#### Environment Management / Feature Flagging

Codename: Kronos

Language:

Overview:

- Full-stack app with UI and API
  - UI to view and create flags; API to emit changes
  - Add some kind of listener in the affected services
- Ability to control differences in environments
  - Test vs. beta. vs. prod
- Feature flags for toggling after deployment, or A/B testing

Consumes:

Requests from:

Emits to:

- Any service using feature flags
  - None currently needed or planned

#### Configuration Management

Codename: Uranus

Language:

Overview:

- Full-stack app with UI and API
  - UI to view and update configs; API to emit changes
- Config distribution across multiple services
- Every service needs its own set of config and env variables
- Store configs in files and etcd (Consul?)

Consumes:

Requests from:

- Uranus UI
  - Create and update configs
- CI/CD Pipeline
  - Send configs when needed for new app

Emits to:

- CI/CD Pipeline (any service with configs)

#### Infrastructure as Code

Codename: Atlas

Language: Terraform

Overview:

- Terraform or other IaC to define and version infrastructure
- IaC with standard configuration is sent when building or modifying services

Consumes:

Requests from:

- CI/CD Pipeline

Emits to:

- Container Orchestration
  - Build new pods and containers

### Monitoring & Logging

#### Health Check / Readiness Probe

Codename: Hera

Language:

Overview:

- Confirm service up and report service mesh liveness
- Something small and light, possibly CNCF service
- If there's a failure, log and alert

Consumes:

- All services

Requests from:

Emits to:

- All services
- Event Stream
- CI/CD Pipeline
  - Sends OK if app is up

#### Logging

Codename: Echo

Language:

Overview:

- Track and record as much data as possible
- Send cleaned data to Event Stream

Consumes:

- All back end services
  - Any services that would handle important or sensitive info

Requests from:

- Retry service
  - Queries to see if there are multiple failures
- Logging UI

Emits to:

- Event Stream
- Logging UI

#### Alerting & Monitoring

Codename: Hermes

Language:

Overview:

- Watch event stream and logs
- Send warnings, trigger kill switches, hold purchases

Consumes:

- Event Stream
  - Trigger alert based on errors or specific alert logs

Requests from:

- Retry Service

Emits to:

- Event Stream
- Notification Delivery

#### Event Stream / Message Service

Codename: Charon

Language:

Overview:

- Watch incoming data, send outgoing messages and logs

Consumes:

- Logging

Requests from:

Emits to:

- Logging DB
- Notification Delivery
- Retry Service

#### Notification Delivery

Codename: Pegasus

Language:

Overview:

- Send message (SMS, Discord, phone app) if alert is triggered
- Message in the event of other important issues

Consumes:

Requests from:

- Alerting & Monitoring
- Broker API
  - Completing trades, account status changes
- Market API
  - Sudden market events

Emits to:

- Message app or phone directly

#### Dead Letter Queue / Retry Service

Codename: Orpheus

Language:

Overview:

- Stores messages that get lost or dropped
- Retries the request

Consumes:

- Logging
- Event Stream

Requests from:

- Logging UI
  - Manual retry attempts

Emits to:

- Event Stream
  - Send log of retry attempt and any success
  - Send alert if retry fails or is high priority

### User Interfaces

#### Account UI (Trade UI)

Codename: Agamemnon

Language:

Overview:

- UI for account status
- Shows buying power, positions, net profit and loss

Consumes:

- Broker API
- Order Management
  - Status of orders in pipeline

Requests from:

- Broker API

Emits to:

- Broker API
- Order Management
  - Manual trades

#### Market UI

Codename: Menelaus

Language:

Overview:

- UI for market data
- Show graph of recent price for observed securities

Consumes:

- Market API

Requests from:

- Market API

Emits to:

- Market API

#### Modeling UI

Codename: Minos

Language:

Overview:

- UI for modeling
- Connect to HMM, Indicator, Model Registry

Consumes:

- Model Registry
- Simulation services
  - Shows results from testing

Requests from:

- HMM Modeling
- Indicator Modeling

Emits to:

- HMM Modeling
- Indicator Modeling
- Simulation services
  - Sends models off to backtest or simulate

#### Logging UI

Codename: Narcissus

Language:

Overview:

- UI for logging
- See logs, events, alerts, etc.

Consumes:

- Logging
- Event Stream
- Log DB

Requests from:

- Event Stream
  - Potential alerts and notifications

Emits to:

- Event Stream
  - Logging everything, including the Logging UI
- Alerting & Monitoring
  - Toggle alerts
- Retry Service
  - Manual retries

### Testing

#### End-to-End Testing

Codename: Dionysus

Language:

Overview:

- End-to-End testing
- Test interaction of services, order pipeline, data storage and retrieval
- Throw fake exceptions and see how downstream services handle it

Consumes:

- CI/CD Pipeline
  - Triggers test suite when new app version is published

Requests from:

Emits to:

- CI/CD Pipeline

### Security & Auth

#### Secret Management

Codename: Cerberus

Language:

Overview:

- Secret management service
  - e.g. Vault, AWS Secrets Manager
- Store API keys, broker credentials, and DB passwords
- Send requested secrets to CI/CD pipeline building new app

Consumes:

Requests from:

- CI/CD Pipeline

Emits to:

- CI/CD Pipeline

#### Secrets Rotation

Codename: Medusa

Language:

Overview:

- Automatic rotation of keys and secrets

Consumes:

Requests from:

- CI/CD Pipeline
- Alerting & Monitoring
  - If app gets a 401 or 403, that's an indication of expired keys

Emits to:

- All services with auth credentials

### Legal & Compliance

#### Compliance / Audit Log

Codename: Themis

Language:

Overview:

- Compliance / Audit Log
- Distinct from general logging
- Immutable, separately stored trade records

Consumes:

- Trade API / Trade DB

Requests from:

Emits to:

- Compliance / Audit DB
