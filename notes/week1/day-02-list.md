# 📒 Day 2 Notes (16-Aug-2026)

## 🎯 Day Objective
Understand Python Lists and become comfortable storing, accessing, modifying, sorting, copying, iterating over, filtering, and processing collections of data through SRE-oriented examples.

## 📚 Concepts Learned

### Lists, indexing and slicing
A list is an ordered, mutable collection.

```python
services = ["payment-api", "orders-api", "inventory-api", "user-api"]
services[0]      # first element
services[-1]     # last element
services[1:3]    # start included, end excluded
services[::-1]   # reverse order
backup_services = services[:]
```
Indexing returns the stored object; slicing returns another list.

### Adding elements
```python
services.append("billing-api")
services.extend(["search-api", "cache-api"])
services.insert(1, "auth-api")
```
- `append()` adds ONE object, even if that object is a list.
- `extend()` adds EACH element of an iterable.
- `insert()` adds an object at a specific position.

### Removing elements
```python
services.remove("inventory-api")
removed_service = services.pop()
del services[2]
```
Use `remove()` when you know the value, `del` when you know the index, and `pop()` when you also need the removed value. Without an index, `pop()` removes the last element.

### Sorting lists
```python
latencies = [120, 450, 95]
latencies.sort()
latencies.sort(reverse=True)
sorted_latencies = sorted(latencies)
```
`sort()` mutates the original list; `sorted()` creates a new sorted list.

### Copying lists
```python
primary_services = ["web-01", "web-02"]
backup_services = primary_services  # same object
backup_services = primary_services[:]
backup_services = primary_services.copy()
```
Assignment does not copy an object. Slicing and `.copy()` create a separate outer list.

### Looping through lists
```python
for service in services:
    print(service)

for index, service in enumerate(services, start=1):
    print(index, service)
```

### Filtering lists
```python
slow_requests = []
for latency in latencies:
    if latency > 300:
        slow_requests.append(latency)
```
Mental model: Collection → Iterate → Evaluate condition → Select matching values → New collection.

### Nested lists
```python
service_metrics = [
    ["payment-api", 82, 71],
    ["orders-api", 45, 60],
    ["inventory-api", 91, 84]
]
```
Each inner list represents a record: `[service_name, cpu, memory]`. Nested lists can be iterated over and processed.

### Accumulator pattern
```python
response_times = [120, 450, 95]
total_latency = 0
for latency in response_times:
    total_latency += latency
average_latency = total_latency / len(response_times)
```
Initialize → Iterate → Update accumulated value → Final result.

Used this pattern to calculate total latency, average latency, number of slow requests and percentage of slow requests.

### Finding maximum and minimum values
```python
max_response_time = response_times[0]
for latency in response_times:
    if latency > max_response_time:
        max_response_time = latency
```
For minimum, reverse the comparison. This demonstrates the logic behind `max()` and `min()`. Check for empty input before accessing the first element.

## 💡 Engineering Learnings
- Lists represent ordered operational data.
- Understand mutation versus returning a new object.
- Multiple variables can reference the same object.
- Choose descriptive variable names and avoid shadowing built-ins.
- Filtering, iteration and accumulation are fundamental processing patterns.
- Implementing built-in operations manually helps understand their logic.
- Readability matters alongside correctness.

## ⚠️ Mistakes I Made
- Assumed assignment created an independent list; use `.copy()` instead.
- Used an already-modified list when comparing `append()` and `extend()`; reset the input for a fair comparison.
- Used `sum = 0`, shadowing Python's built-in `sum()`; use `total_latency` instead.
- Learned to use descriptive loop variables such as `latency` rather than `i` when iterating over values.

## 🚀 Production Takeaways
Lists represent Kubernetes pods, monitoring metrics, incidents and application requests.

Receive data → Iterate → Filter → Analyze → Transform → Produce result.

These fundamentals apply to APIs, Pandas, ML pipelines, Kubernetes automation, observability and the SRE Copilot.

## 🏆 End of Day Reflection
The biggest takeaway was understanding how to store, reference, mutate, iterate over, filter and analyze collections, rather than memorizing methods. Ask: What data am I storing, how will I access it, and should my operation modify the original collection or create a new one?

---

# 📒 Additional List Concepts & Revision (23-Dec-2026)

## 🎯 Objective
Complete essential list syntax for SRE interviews before dictionaries, sets and tuples.

### List comprehension
A concise way to create a new list from an iterable. Filtering is optional.

```python
cpu_usage = [45, 82, 91, 67, 88, 32, 95]
servers = ["web-01", "db-01", "web-02", "cache-01"]
low_cpu = [cpu for cpu in cpu_usage if cpu < 80]
web_servers = [server for server in servers if server.startswith("web")]
cpu_square = [cpu * cpu for cpu in cpu_usage if cpu >= 80]
uppercase_servers = [server.upper() for server in servers]
```
Outputs for the first three: `[45, 67, 32]`, `['web-01', 'web-02']`, `[6724, 8281, 7744, 9025]`.

General syntax: `[expression for item in iterable if condition]`.
Use ordinary loops for complex state tracking.

### zip()
Pairs corresponding elements by position.

```python
servers = ["web-01", "web-02", "db-01", "cache-01"]
cpu_usage = [45, 92, 85, 32]
for server, cpu in zip(servers, cpu_usage):
    print(server, cpu)
high_cpu = [server for server, cpu in zip(servers, cpu_usage) if cpu >= 80]
```
Output: `['web-02', 'db-01']`. The condition evaluates CPU but stores the server name.

By default, `zip()` stops at the shortest iterable. Use `zip(servers, cpu_usage, strict=True)` on Python 3.10+ when lengths must match; unequal lengths raise `ValueError` during iteration.

### any() and all()
```python
cpu_usage = [45, 82, 91, 67, 88, 32, 95]
print(any(cpu >= 90 for cpu in cpu_usage))  # True
print(all(cpu < 100 for cpu in cpu_usage)) # True
print(all(cpu < 80 for cpu in cpu_usage))  # False
```
`any()` checks whether at least one element is truthy; `all()` checks whether every element is truthy. Both short-circuit. `any([])` is False and `all([])` is True; validate empty monitoring results separately.

### Shallow and deep copy — awareness only
Assignment shares the list. `.copy()` creates a new outer list but shares nested objects. `copy.deepcopy()` recursively copies nested lists. No dedicated exercises needed at this stage.

## 💡 Additional Engineering Learnings
- Use comprehension for simple filtering and transformations.
- Use zip for aligned collections; validate mismatched lengths.
- Use any/all for health checks and deployment validation.
- Test empty inputs and exact thresholds (`>=` versus `>`).
- Prefer clear loops for counters, nested iteration and state tracking.

## 🏆 End of Revision Reflection
Lists: Theory ✅ | Hands-on ✅

Interview problem-solving: ongoing during the 10-day bootcamp.
