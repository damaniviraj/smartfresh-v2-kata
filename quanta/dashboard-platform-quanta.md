## Dashboard BI Platform Quantum



### Components and Responsibilities

- **Dashboard Service**

  - Serves the front-end web application that users interact with.
  - Renders all charts, graphs, and data tables, and handles user interactions like filtering by date, region, or product category.

- **Data Aggregation Service**
  - Runs as a background process (cron job) to perform the heavy lifting of data processing.
  - Consumes raw event data from the operational systems and transforms, aggregates, and loads it into the Data Warehouse in a query-optimized format.

- **Report Generation Service**
  - Manages asynchronous requests for data exports.
  - When a user requests a report (e.g., in PDF or CSV format), this service generates the file in the background and notifies the user upon completion, preventing the main dashboard from freezing.

---

### Driving Architectural Characteristics

![Image](/assests/dashboard-arch-characteristics-worksheet.png)

#### Top 3

- **Data Integrity**: The strategic decisions made from this dashboard are mission-critical, so the underlying data must be accurate, complete, and trustworthy to ensure the insights are valid.

- **Performance (Throughput)**: The system must be able to efficiently process and aggregate massive volumes of historical data from hundreds of stores to generate the required insights in a timely manner.

- **Usability**: The dashboard's charts, filters, and overall interface must be intuitive and easy for non-technical managers to understand, allowing them to explore the data and find actionable insights without specialized training.

#### Other Driving Characteristics

- **Scalability**: The platform must scale its data storage and processing power to handle a constantly growing volume of historical data as more stores are added over time.

- **Extensibility**: The architecture must be designed to easily accommodate future requests for new reports, KPIs, data sources, and visualizations as the business's analytical needs evolve.

- **Availability**: The dashboard must be reliably available for managers to access for their regular reporting and decision-making activities.

### Architectural Style Preferred

![Image](/assests/dashbaord-arch-styles.png)

- Microservice implementing CQRS (Command Query Responsibility Segregation)

### Tradeoffs - Mitigation Strategies

- Please refer to the [ADR for Dashboard BI Platform Quanta](/ADR/005-adr.dashboard-platform.architecture-style.md) for a detailed breakdown of trade-offs and mitigation strategies.
