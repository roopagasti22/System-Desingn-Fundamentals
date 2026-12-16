# Scalability and Availability: A Beginner-Friendly Guide

## The big picture

Imagine a small online shop. At first, one computer runs the website, stores its data, and handles every visitor. That may work well while the shop is small. If many more people start shopping, the computer may become slow. If it breaks, the whole shop may go offline.

Two important ideas help solve these problems:

- **Scalability** is the ability of a system to handle more work as demand grows.
- **Availability** is the ability of a system to keep working and be reachable when people need it.

They are related, but they are not the same. A system can handle lots of users when it is running (scalable) but still go offline often (not available). It can also be up almost all the time (available) but become very slow when a crowd arrives (not sufficiently scalable).

## Scalability: handling more work

Think of a restaurant. If more customers arrive, the restaurant can add another cook, or it can replace its small kitchen with a larger one. Computer systems can grow in similar ways.

### Vertical scaling: make one machine bigger

Vertical scaling means upgrading one computer with more resources, such as memory, processor power, or storage.

**Example:** The shop's website runs on a server with 4 GB of memory. It becomes slow, so the owner upgrades it to 16 GB.

**Advantages**

- Usually straightforward to understand and set up.
- The application may need few or no changes.

**Trade-offs**

- There is a limit to how powerful one machine can become.
- Larger machines can be more expensive.
- If that one machine fails, the service may still stop.

### Horizontal scaling: add more machines

Horizontal scaling means adding more computers and sharing the work between them.

**Example:** Instead of one server handling every web request, four servers handle requests together. A **load balancer** directs each visitor's request to a server that can handle it.

**Advantages**

- You can add capacity as demand grows.
- Multiple machines can keep serving users if one machine fails, when the system is designed for it.

**Trade-offs**

- The application and its data may need to be designed for multiple machines.
- Machines must coordinate, and distributing work adds complexity.

### A common scaling challenge: shared resources

Adding website servers may not help if all of them depend on one overloaded database. A database, network connection, or other shared component can become a **bottleneck**: the part that limits the system's overall capacity.

To find a bottleneck, teams measure how the system behaves under realistic workloads. Depending on the results, they might improve database queries, add a cache for frequently used information, or scale the database itself.

### Scaling up and scaling down

Demand changes over time. An online shop may receive many requests during a sale and fewer at night. **Auto-scaling** adjusts the number or size of resources in response to demand. It can save money during quiet periods, but the system needs sensible limits and monitoring so that scaling happens safely.

## Availability: keeping the service usable

A service is available when users can successfully use it. It is not enough for a computer to be switched on: the website also needs to respond correctly.

### Redundancy: avoid relying on just one thing

**Redundancy** means having a spare component or alternate way to provide a service.

**Example:** If a website has two application servers and one fails, the other can continue serving requests. This only works if traffic can be directed to the healthy server and the remaining server has enough capacity.

Redundancy can be used for servers, network connections, power, and data storage. It reduces the chance that one failure will take down the entire service. It does not automatically prevent outages: a shared database or a mistake affecting both servers can still cause one.

### Failover: switch to the backup

**Failover** is the process of switching from a failed or unhealthy component to a working backup.

For example, health checks can notice that a server is not responding and stop sending new requests to it. A backup server then takes on the work. Good failover should be tested; an untested backup may not work when it is needed.

### Backups and replication are different

- **Replication** keeps copies of data on more than one system, often so another system can continue operating if one fails.
- **Backups** are saved copies used to restore data, for example after accidental deletion or corruption.

Replication can copy a mistake or deletion to every copy. Backups provide a separate recovery path, but only if they are protected and restoration is tested.

### Graceful degradation

Sometimes a system cannot provide every feature during a problem. **Graceful degradation** means keeping the most important functions available while temporarily limiting less important ones.

**Example:** During a major sale, a shop might keep browsing and checkout available while pausing product recommendations. This is usually better than the entire website failing.

## Measuring availability

Availability is often described as the percentage of time a service is usable over a period. A rough formula is:

> **Availability = (total time - unavailable time) / total time × 100%**

For a 30-day month, 99% availability allows about 7 hours and 12 minutes of downtime. 99.9% allows about 43 minutes. These figures are approximate and assume downtime is measured consistently.

More nines mean less allowed downtime, but they are harder and often more expensive to achieve. A target should match how important the service is to its users.

Teams may use these terms:

- **SLI (Service Level Indicator):** a measurement, such as the percentage of requests that succeed.
- **SLO (Service Level Objective):** an internal goal for that measurement, such as 99.9% successful requests over a month.
- **SLA (Service Level Agreement):** a published commitment to customers, sometimes with remedies if the commitment is missed.

## How the ideas work together

Suppose a ticket-booking website becomes popular just before a concert:

1. Monitoring shows that requests are slowing down.
2. The system adds more application servers to handle the increased traffic (horizontal scaling).
3. A load balancer shares incoming requests between healthy servers.
4. If one server fails, health checks remove it from rotation and the other servers continue (redundancy and failover).
5. If the database is the bottleneck, the team must address that too; adding web servers alone will not solve it.
6. If demand exceeds safe capacity, the website may briefly limit non-essential features rather than fail completely (graceful degradation).

Scaling helps the system handle more demand. Redundancy, failover, and recovery planning help it stay usable when components fail. A dependable service usually needs both.

## A simple comparison

| Question | Scalability | Availability |
|---|---|---|
| Main concern | Can the system handle more work? | Can people use the system when they need it? |
| Typical problem | Slow responses when traffic grows | Outage when a component fails |
| Common techniques | Add resources, distribute work, find bottlenecks | Redundancy, failover, monitoring, backups |
| Example measure | Requests handled per second at an acceptable speed | Percentage of successful requests or time usable |

## Beginner's checklist

- Measure response times and errors before guessing what needs improvement.
- Identify bottlenecks instead of adding resources everywhere.
- Decide which failures the service should survive.
- Avoid single points of failure for important services.
- Keep backups separate from ordinary replicas and practice restoring them.
- Test failover and scaling behavior before a real emergency.
- Set availability goals that match user needs and cost.
- Monitor the service and make it clear when something is wrong.

## In one sentence

**Scalability helps a system grow to handle more work; availability helps it remain usable when things go wrong.**
