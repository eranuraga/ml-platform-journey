# 📒 Python Strings Notes (23-Dec-2026)

## 🎯 Day Objective
Understand essential string operations for SRE, DevOps and Platform Engineering: hostnames, logs, monitoring metrics and inventories. Advanced text processing is out of scope for now.

## 📚 Concepts Learned

### Strings, indexing and slicing
Strings are ordered and immutable sequences of characters. Methods return results rather than modifying the original string.

```python
hostname = "prod-web-01"
print(hostname[0])    # p
print(hostname[-1])   # 1
print(hostname[:4])   # prod
print(hostname[-2:])  # 01
print(hostname[::-1]) # 10-bew-dorp
```
String slicing returns a string; list slicing returns a list.

### split()
Breaks a string into a list of strings.

```python
hostname = "prod-web-01"
print(hostname.split("-"))  # ['prod', 'web', '01']
log = "2026-12-23 ERROR payment-api Connection timeout"
print(log.split(maxsplit=3))
```
Output: `['2026-12-23', 'ERROR', 'payment-api', 'Connection timeout']`.
Without a separator, split uses whitespace. `maxsplit` preserves the remaining message.

### join()
Combines strings using a separator.

```python
servers = ["web-01", "web-02", "db-01"]
print(",".join(servers))
print(" | ".join(servers))
print("\n".join(servers))
```
Mental model: String → split → List of strings → join → String.
Convert numeric elements to strings before joining.

### strip(), lower() and upper()
```python
hostname = "   WEB-01   \n"
print(hostname.strip().lower())  # web-01
print("web-01".upper())          # WEB-01
```
`strip()` removes surrounding whitespace, `lstrip()` removes leading whitespace, and `rstrip()` removes trailing whitespace. Internal whitespace is preserved. Chaining methods is useful for normalization.

### startswith() and endswith()
```python
servers = ["prod-web-01", "stage-web-01", "prod-db-01"]
production = [s for s in servers if s.startswith("prod-")]
files = ["catalina.out", "application.log", "config.yaml", "access.log"]
log_files = [f for f in files if f.endswith(".log")]
```
Both methods return Boolean values.

### replace()
```python
hostname = "prod-web-01"
stage_hostname = hostname.replace("prod-", "stage-")
```
The original string is unchanged. By default all matching occurrences are replaced; an optional count limits replacements.

### Searching strings
```python
log = "ERROR payment-api ERROR Connection timeout"
print("ERROR" in log)       # True
print(log.find("payment-api")) # 6
print(log.find("WARNING"))  # -1
print(log.count("ERROR"))   # 2
```
`in` checks existence, `find()` returns the first starting index (or -1), and `count()` counts non-overlapping occurrences.

### Type conversion and f-strings
```python
cpu = int("85")
memory = int("72")
latency = float("120.5678")
server = "web-01"
print(f"{server}: CPU={cpu}%, Latency={latency:.2f} ms")
```
Output: `web-01: CPU=85%, Latency=120.57 ms`. Invalid numeric strings raise `ValueError`.

## 🛠️ Practical SRE Exercises — Reviewed Solutions

### 1. Extract hostname information
```python
hostname = "prod-payment-api-03"
parts = hostname.split("-")
print(f"Environment: {parts[0]}")
print(f"Service: {'-'.join(parts[1:-1])}")
print(f"Instance: {parts[-1]}")
```
Output: prod, payment-api, 03. This assumes the first and last fields represent environment and instance.

### 2. Normalize server names
```python
servers = ["  WEB-01 ", " DB-01\n", "Cache-01 ", "  WEB-02"]
clean_servers = [server.strip().lower() for server in servers]
print(clean_servers)
```
Output: `['web-01', 'db-01', 'cache-01', 'web-02']`.

### 3. Filter application logs
```python
logs = [
    "INFO Application started",
    "ERROR Database connection failed",
    "WARNING High CPU utilization",
    "ERROR Request timeout",
    "INFO Health check passed"
]
filtered_logs = [log for log in logs if log.startswith("ERROR")]
print(filtered_logs)
print(f"Total errors: {len(filtered_logs)}")
```
Two error logs are selected.

### 4. Parse an application log
```python
log = "2026-12-23 ERROR payment-api Database connection failed"
parsed_log = log.split(maxsplit=3)
print(f"Date: {parsed_log[0]}")
print(f"Level: {parsed_log[1]}")
print(f"Service: {parsed_log[2]}")
print(f"Message: {parsed_log[3]}")
```
The complete error message remains intact.

### 5. Parse monitoring metrics
```python
metrics = "web-01,85,72,450"
values = metrics.split(",")
server = values[0]
cpu = int(values[1])
memory = int(values[2])
latency = int(values[3])
print(f"Server: {server}")
print(f"CPU: {cpu}%")
print(f"Memory: {memory}%")
print(f"Latency: {latency} ms")
if cpu >= 80 or memory >= 80:
    print("Status: CRITICAL")
else:
    print("Status: HEALTHY")
```
Expected status: CRITICAL.

## ⚠️ Mistakes I Made
- Used `strip()` without `lower()` in normalization. Read every requirement and chain both methods.
- Hardcoded hostname positions. Correct for the supplied input, but slicing and join handle variable-length service names better.
- Used `if {int(values[1])} or {int(values[2])} > 80:`. Curly braces outside f-strings create sets in this example. A nonempty set is truthy, so the condition incorrectly succeeds.
- `if cpu or memory >= 80:` does not compare both metrics. Use `if cpu >= 80 or memory >= 80:`.
- Used `>` rather than `>=`. Test values below, equal to and above the threshold.

## 💡 Engineering Learnings
- Parse structured text using split and preserve messages with maxsplit.
- Clean and normalize incoming data before comparing it.
- Combine string methods with list comprehension.
- Convert numeric strings before comparisons.
- Test multiple inputs; correct output for one example does not prove correct logic.

## 🚀 Production Takeaways
Raw data → Parse → Clean → Normalize → Filter → Transform → Generate result.

Applicable to application logs, Linux and Kubernetes automation, API responses, monitoring, incident troubleshooting, CI/CD, MLOps and the SRE Copilot.

## 🏆 End of Day Reflection
The objective is to understand how strings work with lists, loops and conditions to process operational data, rather than memorize methods independently.

Strings: Theory ✅ | Hands-on ✅

Next: Dictionaries, Sets and Tuples, followed by the 10-day problem-solving bootcamp.
