# SmartFresh Operations Core – Expiry-Driven Pricing Quanta  

## Components and Responsibilities  

### Inventory Service  
- Provides access to perishable product stock levels and expiry information.  
- Acts as the primary source of truth for product availability and shelf-life data.  
- Supplies product candidates for discounting workflows triggered by cron jobs.  

### Scanning Service  
- Interfaces with in-store scanning hardware (barcode/RFID).  
- Captures product identifiers, expiry dates, and movement events.  
- Sends enriched product data into the Operations Core for processing.  

### Products List Service  
- Maintains master catalog of SKUs including product attributes, base pricing, and expiry rules.  
- Ensures consistent reference data across inventory, AI models, and pricing rules.  
- Supports updates to expiry handling and pricing policies for specific categories.  

### Cron Job Service  
- Periodically initiates expiry-driven workflows (e.g., hourly scans, nightly reconciliation).  
- Orchestrates batch tasks such as model retraining or data refreshes.  
- Triggers Inventory and Product List queries to identify near-expiry items.  

### Data Ingestion Service  
- Collects and normalizes inputs from Inventory, Scanning, and POS systems.  
- Prepares feature vectors (expiry, velocity, promotions, environment) for the AI model.  
- Ensures high-quality, clean data for reliable decision-making.  

### AI Model Service  
- Consumes normalized feature data and generates **discount recommendations**.  
- Optimizes pricing to maximize profit while reducing spoilage.  
- Produces explainability metadata (reason codes, key influencing factors).  
- Supports model versioning and evolution to newer algorithms.  

### Pricing Rule Service  
- Applies business guardrails and compliance checks to AI-generated prices.  
- Enforces rules such as minimum margins, category-specific discount limits, and regulatory constraints.  
- Publishes validated **`DiscountApproved`** events for downstream consumption.  

### SmartFresh Operations Core  
- Integration and orchestration hub for expiry-driven pricing workflows.  
- Publishes final approved prices to:  
  - **POS systems** → ensure checkout reflects discounted price.  
  - **ESL systems** → update shelf labels in real time.  
  - **Notification services** → alert staff about markdown actions.  
- Ensures consistency across all retail touchpoints.  

---

## Driving Architectural Characteristics  

### Top 3  
1. **Evolvability** – Must allow new AI models, updated expiry rules, and pricing strategies to be incorporated seamlessly without major rework.  

2. **Workflow Reliability** – A configurable and error-resilient workflow is essential to ensure that expiry detection, AI recommendations, and price updates are executed on time.  

3. **Configurability** – The system must enable easy setup of pricing thresholds, cron frequencies, and hardware integrations without code changes.  

---  

## Other Driving Characteristics  
- **Scalability** – Must handle large volumes of products, multiple stores, and seasonal peaks without degrading performance.  
- **Auditability** – All pricing decisions (AI recommendations, rule overrides, final discounts) must be logged for transparency and compliance.  
- **Maintainability** – Easy to adapt workflows (e.g., add new data sources like weather or promotions).  
- **Performance** – Pricing updates should propagate quickly from detection to ESL/POS, minimizing delays.  
- **Resilience** – Failures in scanning or device communication should trigger retries and fallback strategies.  

---  

## Architectural Style  
- **Microservices + Event-Driven Orchestration**  
  - Each service handles a single responsibility.  
  - SmartFresh Operations Core acts as the event hub and orchestrator.  
  - Events like `NearExpiryDetected`, `DiscountProposed`, and `DiscountApproved` drive t
