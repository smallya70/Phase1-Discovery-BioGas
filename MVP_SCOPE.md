# BioGasOps MVP Scope

## MVP Principle

The MVP should solve the daily operating pain of one plant before attempting a full enterprise platform.

The first version should focus on:

> Feedstock to gas production to maintenance to dispatch visibility.

## In Scope

### 1. User And Role Management

Roles:

- Admin
- Owner/management
- Plant manager
- Operator
- Maintenance
- Dispatch/accounts
- Viewer

### 2. Plant Master

Store:

- Plant name
- Location
- Plant type
- Capacity
- Digester details
- Gas purification system
- Compression system
- Commissioning date
- Owner/operator details

### 3. Equipment Register

Track major assets:

- Digesters
- Pumps
- Blowers
- Compressors
- Scrubbers
- H2S removal system
- Moisture traps
- Gas holder
- Genset
- Valves and instruments

Fields:

- Equipment tag
- Make/model
- Capacity
- Installation date
- Maintenance frequency
- Criticality

### 4. Feedstock Tracking

Capture:

- Date
- Vendor/source
- Feedstock type
- Quantity
- Moisture estimate
- Rejected quantity
- Transport cost
- Rate
- Remarks/photo

### 5. Daily Operations Log

Capture:

- Shift/date
- Feedstock fed
- Digester temperature
- pH
- gas produced
- methane percentage
- H2S
- pressure readings
- power consumption
- downtime
- operator remarks

### 6. Gas And Product Dispatch

Capture:

- Raw biogas produced
- CBG produced
- CBG dispatched
- Buyer
- Cylinder/cascade details
- FOM/LFOM manure generated
- manure dispatched/sold

### 7. Maintenance

Capture:

- Breakdown ticket
- Preventive maintenance schedule
- Equipment affected
- Downtime duration
- Spare used
- Root cause
- Action taken
- Status

### 8. Dashboard

Show:

- Today's production
- Production vs target
- Methane percentage trend
- Feedstock consumed
- Gas yield per ton feedstock
- Downtime by equipment
- Pending maintenance
- Dispatch summary
- Basic profitability estimate

### 9. Reports

Exports:

- Daily plant report
- Monthly production report
- Feedstock report
- Maintenance report
- Dispatch report
- Exception report

## Out Of Scope For MVP

Do not include in first version:

- Full accounting
- Full procurement system
- Detailed engineering calculations
- Native mobile app
- SCADA integration
- Advanced AI
- Predictive maintenance
- CFD/ROM digital twin
- Multi-tenant white-label EPC portal

These can come after validation.

## Later Modules

- Sales CRM
- EPC execution tracking
- Engineering document control
- Inventory and spares
- Compliance workflow
- SCADA/IoT integration
- ROM/CFD-based analytics
- Sensor anomaly detection
- AI agent recommendations

