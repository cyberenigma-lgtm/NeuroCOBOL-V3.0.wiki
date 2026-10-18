# ⚡ REST API & Microservices Guide — NeuroCOBOL V3.0

## 📌 Microservice Bridge Overview

NeuroCOBOL V3.0 features a built-in Flask REST API microservice (`HERRAMIENTAS/neurocobol_api_server.py`) serving compilation, transpilation, and BCD math calculations over HTTP.

---

## 🚀 Running the API Server

```bash
python HERRAMIENTAS/neurocobol_api_server.py
```
Default Server Port: `http://localhost:5050`

---

## 📡 REST Endpoints Reference

### 1. `GET /api/neurocobol/health`
Returns system status, authority seal, and Safe Creative registration details.

**Response**:
```json
{
  "status": "ONLINE",
  "system": "NeuroCOBOL V3.0 Microservice Bridge",
  "authority_seal": "0x4359454E",
  "author": "cyberenigma-lgtm (Noxferion) (Noxferion)",
  "safe_creative_id": "2609217054592",
  "safe_creative_url": "https://www.safecreative.org/work/2609217054592-neurocobol-v3-0-lenguaje-de-orquestacion-cognitiva-compilador-y-runtime-soberano",
  "ip_registration": "00765-02939466"
}
```

### 2. `POST /api/neurocobol/transpile-legacy`
Transpiles legacy COBOL copybooks into NeuroCOBOL V3.0 code.

**Payload**:
```json
{
  "code": "01 BALANCE PIC 9(10)V99 COMP-3."
}
```

### 3. `POST /api/neurocobol/calculate-comp3`
Executes exact 18-digit BCD calculations over HTTP.

**Payload**:
```json
{
  "val1": "10000.50",
  "val2": "250.75",
  "op": "+"
}
```
