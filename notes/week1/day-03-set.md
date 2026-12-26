# 📒 Day 3 Notes - Python Sets (17-Aug-2026)

## 🎯 Day Objective

Understand Python Sets and become comfortable working with unique values, membership checks, deduplication, and set operations such as union, intersection, and difference.

The focus was to understand how Sets can be useful for SRE-oriented problems such as identifying unique services, correlating recently deployed services with alerts, and comparing groups of operational data.

---

# 📚 Concepts Learned

## Sets

A Set is a collection of **unique values**.

Example:

```
services = {
    "payment-api",
    "orders-api",
    "inventory-api"
}
```

Unlike Lists, Sets do not allow duplicate values.

For example:

```
services = {
    "payment-api",
    "orders-api",
    "payment-api"
}
```

results in a Set containing only:

```
payment-api
orders-api

```

Important learning:

> Sets are useful when uniqueness matters and when I need to perform membership or comparison operations.

---

## Creating an Empty Set

An empty Set cannot be created using:

```
services = {}
```

because:

```
{}
```

creates an empty Dictionary.

An empty Set must be created using:

```
services = set()
```

This is an important Python-specific distinction.

---

## Adding Values

Values can be added to a Set using:

```
services.add("billing-api")
```

Adding the same value more than once does not create duplicates:

```
services.add("billing-api")
services.add("billing-api")
```

The Set still contains only one `"billing-api"` entry.

This demonstrates the unique-value property of Sets.

---

## Removing Values

A value can be removed using:

```
services.remove("billing-api")
```

`remove()` expects the value to exist.

A safer alternative is:

```
services.discard("billing-api")
```

The difference is:

```
remove()
    ↓
Value must exist
    ↓
Otherwise raises KeyError


discard()
    ↓
Value may or may not exist
    ↓
No error if missing

```

This distinction is useful when processing data where the existence of an element cannot always be guaranteed.

---

## Set Membership

Sets are particularly useful for checking whether a value exists.

Example:

```
critical_services = {
    "payment-api",
    "inventory-api"
}
```

Membership can be checked using:

```
print("payment-api" in critical_services)
```

which returns:

```
True

```

while:

```
print("orders-api" in critical_services)
```

returns:

```
False

```

This makes Sets useful for questions such as:

> Is this service part of the critical-service group?

> Has this service already been processed?

> Is this service present in the affected-service set?

---

## Deduplicating a List Using a Set

A common use case is converting a List into a Set to remove duplicates.

Given:

```
affected_services = [
    "payment-api",
    "orders-api",
    "payment-api",
    "inventory-api",
    "orders-api",
    "payment-api"
]
```

A Set can be created:

```
affected_set = set(affected_services)
```

This produces a collection containing only unique services.

The Set can be converted back to a List:

```
affected_list = list(affected_set)
```

Important learning:

> Sets are useful for deduplication, but converting a List to a Set does not preserve the original ordering in the same way a List does.

Therefore, a Set should not be chosen when the original order is important.

---

# Set Union

Union combines all unique values from two Sets.

Given:

```
alerting_services = {
    "payment-api",
    "orders-api",
    "inventory-api"
}

recently_deployed = {
    "payment-api",
    "billing-api",
    "inventory-api"
}
```

Union can be performed using:

```
alerting_services | recently_deployed
```

or:

```
alerting_services.union(recently_deployed)
```

The result contains every unique service appearing in either Set.

Mental model:

```
A ∪ B

Everything in A
+
Everything in B

```

For the example:

```
payment-api
orders-api
inventory-api
billing-api

```

---

# Set Intersection

Intersection returns values that are present in **both Sets**.

Using:

```
alerting_services.intersection(recently_deployed)
```

or:

```
alerting_services & recently_deployed
```

the result is:

```
payment-api
inventory-api

```

because those services are:

- Alerting
- AND recently deployed

This creates a simple incident-correlation rule:

```
Alerting Services
       ∩
Recently Deployed
       ↓
Potential deployment-related incidents

```

This is an important conceptual connection to the future SRE Copilot.

---

# Set Difference

Difference returns values that exist in the first Set but not in the second.

Example:

```
alerting_services - recently_deployed
```

means:

> Services that are alerting but were not recently deployed.

The reverse:

```
recently_deployed - alerting_services
```

means:

> Services that were recently deployed but are not currently alerting.

Important learning:

> Set difference is directional.

Therefore:

```
A - B

```

is not the same as:

```
B - A

```

The meaning depends on which Set is on the left side.

---

# Set Intersection with Critical Services

Sets can also be used to identify overlap between operational categories.

Example:

```
critical_services = {
    "payment-api",
    "inventory-api"
}
```

Then:

```
critical_services.intersection(recently_deployed)
```

identifies services that are both:

- Critical
- Recently deployed

Similarly:

```
critical_services.intersection(alerting_services)
```

identifies services that are:

- Critical
- Alerting

This allows multiple operational conditions to be correlated using Set operations.

---

# Subset & Superset

Learned how to check whether all elements of one Set exist inside another.

Example:

```
critical = {
    "payment-api",
    "inventory-api"
}

all_services = {
    "payment-api",
    "inventory-api",
    "orders-api",
    "billing-api"
}
```

Check:

```
critical.issubset(all_services)
```

and:

```
all_services.issuperset(critical)
```

Both express the same relationship from opposite directions.

Mental model:

```
critical ⊆ all_services

therefore:

all_services ⊇ critical

```

This is useful for reasoning about whether one operational group is completely contained within another.

---

# Combining Lists, Dictionaries and Sets

One of the most useful exercises was combining the collection types learned so far.

Given:

```
services = [
    {
        "name": "payment-api",
        "status": "UP",
        "cpu": 92
    },
    {
        "name": "orders-api",
        "status": "UP",
        "cpu": 55
    },
    {
        "name": "inventory-api",
        "status": "DOWN",
        "cpu": 88
    },
    {
        "name": "billing-api",
        "status": "UP",
        "cpu": 40
    }
]
```

and:

```
recently_deployed = {
    "payment-api",
    "inventory-api"
}
```

the service data can be processed using Lists and Dictionaries, while Set operations can be used for correlation.

For example:

```
Service Data
     ↓
Find High CPU Services
     ↓
Convert to Set
     ↓
Intersect with Recently Deployed
     ↓
Potential Deployment-Related Issue

```

This demonstrates how different Python collection types can work together to solve a practical engineering problem.

---

# SRE Incident Correlation

The final exercise combined:

- List of Dictionaries
- Dictionary lookups
- Conditions
- Lists
- Sets
- Set intersection

The goal was to identify services that were both operationally unhealthy and recently deployed.

Conceptually:

```
Service Data
    │
    ├── Status = DOWN
    │
    ├── CPU > 80
    │
    └── Recently Deployed
            │
            ▼
      Correlation
            │
            ▼
Potential Incident

```

For example:

```
DOWN:
inventory-api

HIGH CPU:
payment-api
inventory-api

RECENTLY DEPLOYED:
payment-api
inventory-api

```

The overlap identifies:

```
inventory-api

```

as a potential deployment-related incident.

Important learning:

> The Set operation is only part of the solution. The important engineering skill is translating operational conditions into explicit data-processing rules.

---

# 💡 Engineering Learnings

- Sets are useful when uniqueness matters.
- Sets are particularly useful for membership checks and comparing groups of data.
- Converting a List to a Set is a simple way to remove duplicates.
- Sets do not provide List-style positional indexing.
- `remove()` raises an error when the value does not exist, while `discard()` safely ignores a missing value.
- Union combines unique values from multiple Sets.
- Intersection identifies values shared by multiple Sets.
- Difference identifies values unique to the first Set.
- Set difference is directional.
- Subsets and supersets describe containment relationships between Sets.
- Sets can work together with Lists and Dictionaries to build useful operational data-processing logic.
- Choosing the appropriate collection type is part of modeling the problem correctly.

---

# ⚠️ Mistakes I Made

Initially used:

```
services = {}
```

when thinking about an empty Set.

Learned that `{}` creates an empty Dictionary.

The correct way to create an empty Set is:

```
services = set()
```

---

Initially used a Set operation without storing or printing the result:

```
alerting_services.union(recently_deployed)
```

The operation returns a new Set, but the result is discarded if it is not assigned or printed.

For example:

```
all_services = alerting_services.union(
    recently_deployed
)
```

or:

```
print(
    alerting_services.union(
        recently_deployed
    )
)
```

---

During the final incident-correlation exercise, initially used the DOWN services directly as the final incident result.

The result happened to be correct for the given data, but the actual rule should combine all relevant conditions.

The intended logic is:

```
DOWN
  ∩
HIGH CPU
  ∩
RECENTLY DEPLOYED

```

This reinforced an important lesson:

> Getting the expected answer is not enough; the implemented logic should represent the actual business or operational rule.

---

# 🚀 Production Takeaways

Sets can be extremely useful in SRE and Platform Engineering when comparing groups of operational entities.

Examples:

```
Alerting Services
       ∩
Recently Deployed Services
       ↓
Potential Deployment-Related Incidents

```

Other examples include:

```
Affected Services
       ∩
Critical Services
       ↓
High-Priority Incidents

```

and:

```
Recently Changed Services
       -
Currently Alerting Services
       ↓
Services Changed Without Current Alerts

```

This type of set-based correlation is a simple foundation for the kind of operational reasoning an SRE Copilot could eventually perform using data from:

- Prometheus
- Kubernetes
- Deployment systems
- Incident management systems
- Logs
- Cloud APIs

The Set operations themselves are simple, but combining multiple data sources and defining the correct correlation rules is where the real engineering value appears.

---

# 🏆 End of Day Reflection

Today's biggest takeaway was understanding that Sets are not simply Lists without duplicates.

They solve a different class of problems.

Sets are particularly useful when I need to answer questions such as:

> "Is this value present?"

> "Which values exist in both groups?"

> "Which values are unique to one group?"

> "Which services are affected by multiple conditions?"

The incident-correlation exercise was especially useful because it connected the Python fundamentals from the last few days:

```
Lists
  +
Dictionaries
  +
Conditions
  +
Sets
  ↓
Operational Correlation

```

This also gave me a first small glimpse of how the future SRE Copilot could reason over different sources of operational data.

From today onwards, when working with collections I'll consciously ask:

> **"Do I need ordering, named attributes, uniqueness, or comparison between groups?"**

That question will help me choose between Lists, Tuples, Dictionaries, and Sets more intentionally.

**Sets: Theory ✅ | Hands-on ✅**

---

# 📒 Sets — Revision & Additional Concepts (26-Dec-2026)

## 🎯 Revision Objective

Complete Set fundamentals for SRE interviews and simplify inventory comparison, deployment validation and deduplication using the right data structure.

## 📚 Additional Concepts

### Set Properties

A Set is an unordered, mutable collection of unique, hashable elements. It has no positional indexing or slicing. Strings, integers and tuples containing only hashable elements can be members; Lists and Dictionaries cannot.

| Property | List | Dictionary | Set |
|---|---|---|---|
| Ordering | Preserved | Insertion order (Python 3.7+) | Not guaranteed |
| Duplicates | Allowed | Unique keys | Unique elements |
| Membership | O(n) | O(1) average for keys | O(1) average |
| Access | Index | Key | Membership / iteration |

Hash-based membership can degrade in the worst case. Use a Set when uniqueness or repeated membership checks matter, not when original ordering matters.

### Adding Multiple Elements — `update()`

```python
servers = {"web-01", "web-02"}
servers.update(["db-01", "cache-01", "web-01"])
print(len(servers))  # 4
```

Mental model: `add()` adds one hashable element; `update()` adds elements from an iterable. Both mutate the original Set.

### Additional Removal Methods

```python
servers = {"web-01", "web-02", "db-01"}
removed = servers.pop()  # Removes and returns an arbitrary element
servers.clear()          # Removes all elements
```

`pop()` raises `KeyError` on an empty Set. Unlike List `pop()`, it does not accept an index. `clear()` safely empties the Set.

### Symmetric Difference

Returns elements present in either Set but not both.

```python
expected = {"web-01", "web-02", "db-01"}
running = {"web-01", "db-01", "cache-01"}

drift = expected ^ running
# Equivalent: expected.symmetric_difference(running)
print(drift)       # {'web-02', 'cache-01'} (order may vary)
print(len(drift))  # 2
```

| Operation | Operator | Mental model |
|---|---|---|
| Union | `A \| B` | All unique elements |
| Intersection | `A & B` | Common elements |
| Difference | `A - B` | In A but not B |
| Symmetric difference | `A ^ B` | In either, but not both |

These operations return new Sets; they do not mutate their inputs.

### Disjoint Sets

```python
prod = {"web-01", "db-01"}
stage = {"web-02", "db-02"}
print(prod.isdisjoint(stage))  # True
```

`isdisjoint()` returns True when there are no common elements. Useful for checking whether two inventories overlap.

### Set Comprehension

```python
servers = [" WEB-01 ", "web-01", " DB-01", "db-01 "]
normalized = {server.strip().lower() for server in servers}
print(normalized)  # {'web-01', 'db-01'} (order may vary)
```

General syntax: `{expression for item in iterable if condition}`. The condition is optional.

| Collection | Comprehension |
|---|---|
| List | `[expression for item in iterable]` |
| Dictionary | `{key: value for item in iterable}` |
| Set | `{expression for item in iterable}` |

Normalize before deduplicating when case or whitespace differences should be ignored.

## 🛠️ Practical SRE Exercises — December 26

### 1. Unique Monitoring Alerts

```python
alerts = ["HighCPU", "DiskFull", "HighCPU", "MemoryHigh",
          "DiskFull", "NetworkDown", "HighCPU"]
unique_alerts = set(alerts)
print(f"Total alerts: {len(alerts)}")
print(f"Unique alerts: {len(unique_alerts)}")
print(f"Duplicate occurrences: {len(alerts) - len(unique_alerts)}")
```

Expected: 7 total, 4 unique, 3 duplicate occurrences beyond the first occurrence of each alert.

### 2. Server Inventory Management

```python
servers = {"web-01", "web-02", "db-01"}
servers.add("cache-01")
servers.add("web-01")
servers.remove("db-01")
servers.discard("db-02")
print(servers)
print(f"Total servers: {len(servers)}")
```

Expected: web-01, web-02 and cache-01; total 3.

### 3. Infrastructure Drift Detection

```python
expected_servers = {"web-01", "web-02", "web-03", "db-01", "db-02"}
running_servers = {"web-01", "web-03", "db-01", "cache-01"}

print(f"Missing: {expected_servers - running_servers}")
print(f"Unexpected: {running_servers - expected_servers}")
print(f"Matching: {expected_servers & running_servers}")
print(f"Total unique servers: {len(expected_servers | running_servers)}")
print(f"Total discrepancies: {len(expected_servers ^ running_servers)}")
```

Expected: missing web-02 and db-02; unexpected cache-01; matching web-01, web-03 and db-01; 6 unique servers; 3 discrepancies.

Previously this required three explicit loops using Lists. Set operations express the same requirements directly when inventories represent unique names.

### 4. Deployment Readiness Validation

```python
required_services = {"payment-api", "orders-api", "auth-api"}
running_services = {"payment-api", "orders-api", "inventory-api"}
missing = required_services - running_services
print(f"Deployment ready: {len(missing) == 0}")
print(f"Missing services: {missing}")
```

Expected: False; missing auth-api.

Equivalent readiness checks:

```python
required_services.issubset(running_services)
not missing
```

An empty Set is falsy. This check establishes inventory presence only, not actual service health. Validate that the required inventory is valid before relying on the result.

### 5. Normalize and Deduplicate Server Names

```python
servers = [" WEB-01 ", "web-01", " DB-01", "db-01 ",
           "CACHE-01", " cache-01 "]
normalized_servers = {server.strip().lower() for server in servers}
print(normalized_servers)
```

Expected: web-01, db-01 and cache-01, in any order.

## ⚠️ Mistakes I Made During Revision

- Printed `expected_servers ^ running_servers` for the total discrepancy count. The Set contains the discrepant names; `len(expected_servers ^ running_servers)` gives the count.
- Converted the raw server names to a Set, then used List comprehension and converted back to a Set. This produced the correct result, but did not satisfy the Set comprehension requirement. The initial Set conversion also did not remove any duplicates in this particular input because case and whitespace differed.
- Learning: read the full requirements, including the requested output type and implementation constraints.

## 💡 Engineering Learnings

- Choosing the right data structure can eliminate unnecessary explicit loops.
- Set difference is directional; symmetric difference identifies discrepancies in both directions.
- Use `len()` when the requirement is a count, not the collection itself.
- Set-based comparison ignores duplicate multiplicity; use frequency counting when counts matter.
- Normalize identifiers before deduplication when the operational rules allow it.
- Incident correlation identifies candidates for investigation, not proof of causation.

## 🏆 Revision Reflection

Sets complement Lists and Dictionaries. I can use Lists for ordered records, Dictionaries for named attributes and counts, and Sets for unique identities and inventory comparison.

December 26 exercises: **48/50 (96%)**, before corrections. All five approaches were reviewed; the two improvements above are included in the corrected examples.

**Sets: Theory ✅ | Hands-on ✅**

Next: Tuples and fundamentals revision (27-Dec-2026), followed by the 10-day SRE problem-solving bootcamp.
