# 🔄 Legacy COBOL Migration Guide — NeuroCOBOL V3.0

## 📌 Transpiling Legacy Mainframe COBOL

Enterprise organizations operating legacy mainframes (IBM Enterprise COBOL, Micro Focus, GNU COBOL) can modernize their copybooks and business logic using the native **NeuroCOBOL Legacy Bridge (`nc_legacy_bridge`)**.

---

## 🛠️ Native ANSI C99 Legacy Bridge (`HERRAMIENTAS/nc_legacy_bridge.c`)

The standalone C99 tool automatically parses legacy copybook syntax (`PIC X`, `PIC 9(n)V99`, `COMP-3`, `DISPLAY`, `COMPUTE`, `MOVE`, `ADD`, `SUBTRACT`) and transpiles it into clean **NeuroCOBOL V3.0** syntax or directly into ANSI C99 / UPL+:

### Example Input (Legacy COBOL):
```cobol
01 ACCOUNT-BALANCE  PIC 9(10)V99 COMP-3.
01 CUSTOMER-NAME    PIC X(30).
DISPLAY "PROCESSING FINANCIAL SETTLEMENT"
```

### Example Output (NeuroCOBOL V3.0):
```neurocobol
PROGRAMA ModuloTranspilado.

DATOS
    DEFINIR ACCOUNT-BALANCE COMO NUMERO COMPRIMIDO 9(10)V99
    DEFINIR CUSTOMER-NAME COMO TEXTO TAMAÑO 30

LOGICA
    MOSTRAR "Iniciando ejecucion de modulo COBOL transpilado..."
    MOSTRAR "PROCESSING FINANCIAL SETTLEMENT"
    MOSTRAR "Ejecucion de modulo finalizada con codigo de estado 0."

FIN PROGRAMA.
```

---

## ⚡ Running the Native C99 Transpiler & BCD Bridge

```bash
# Transpile copybook to NeuroCOBOL (.ncb)
nc_legacy_bridge.exe copybook.cob migrado.ncb

# Transpile copybook directly to ANSI C99 / UPL+ with canary memory protection
nc_legacy_bridge.exe copybook.cob -o transaccion_upl.c --upl

# Exact 18-digit BCD math evaluation (zero IEEE-754 drift)
nc_legacy_bridge.exe --calc-bcd 10000.50 + 250.75
```
