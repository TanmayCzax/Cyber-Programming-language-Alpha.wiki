Welcome to Cyber+ programming language
# Cyber+ Programming Language

Cyber+ is a **domain-specific programming language (DSL)** focused on **cybersecurity automation and analysis**.  
It is open-source and uses the **`.cyp` file extension**.

---

## Quick Links

- [Getting Started](Getting-Started)
- [Language Guide](Language-Guide)
- [Standard Library](Standard-Library)
- [Contributing](Contributing)

---

## Features

- Purpose-built for cybersecurity
- Simple, readable syntax
- Built-in security functions
- VS Code support
- Open-source and extensible

---

## Example (.cyp)

```cyp
create ip = "127.0.0.1";
create port = 80;

Ping(ip);
Scan_Port(ip, port);
Export_Report("json");