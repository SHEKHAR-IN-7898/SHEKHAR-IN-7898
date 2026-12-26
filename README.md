# Hi, I'm Shekhar Jaipale

I'm a computer science student building web applications and studying how databases behave under load. I’m especially interested in how teams can use the same records for everyday work, analytics, and AI-assisted search.

## Selected projects

### [HTAP E-Commerce System](https://github.com/SHEKHAR-IN-7898/htap-ecommerce-system)

What happens to order lookups when a sales report runs at the same time? I built a benchmark that runs both workloads together. PostgreSQL handles orders, and ClickHouse runs reports on a snapshot of the data. The trade-off is freshness. Reports reflect the last sync.

The [benchmark results](https://github.com/SHEKHAR-IN-7898/htap-ecommerce-system#benchmark-results) cover 500,000 orders and one million order items, with median and tail latency for each workload.

### [Workshop Memory OS](https://github.com/SHEKHAR-IN-7898/-workshop-memory-os)

A mechanic can look up a vehicle’s service history across invoices, PDFs, and imported records. The assistant uses retrieved records to answer questions. PostgreSQL row-level security keeps each workshop’s records separate.

### [Home Buddy](https://github.com/SHEKHAR-IN-7898/home-buddy)

Customers browse home services and book a professional. Service providers use a dashboard to manage bookings, workers, and revenue. Both views share a PostgreSQL database.

## Tools I use

Python · TypeScript · SQL · React · Node.js · PostgreSQL · ClickHouse · Docker
