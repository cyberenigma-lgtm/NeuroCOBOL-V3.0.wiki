# 🔄 Legacy COBOL Migration Guide — NeuroCOBOL V3.0

## 📌 Transpiling Legacy Mainframe COBOL

Enterprise organizations operating legacy mainframes (IBM Enterprise COBOL, Micro Focus, GNU COBOL) can modernize their copybooks and business logic using the **NeuroCOBOL Legacy Bridge**.

---

## 🛠️ Python Legacy Bridge (`HERRAMIENTAS/legacy_cobol_bridge.py`)

The bridge automatically parses legacy copybook syntax (`PIC X`, `PIC 9(12)V99`, `COMP-3`, `DISPLAY`) and transpiles it into clean **NeuroCOBOL V3.0** syntax:

### Example Input (Legacy COBOL):
```cobol
01 ACCOUNT-BALANCE  PIC 9(10)V99 COMP-3.
01 CUSTOMER-NAME    PIC X(30).
DISPLAY "PROCESSING FINANCIAL SETTLEMENT"
```

### Example Output (NeuroCOBOL V3.0):
```neurocobol
PROGRAM MigracionSoberana
DATOS
    DEFINIR ACCOUNT-BALANCE COMO NUMERO COMPRIMIDO 9(10)V99
    DEFINIR CUSTOMER-NAME COMO TEXTO TAMAÑO 30
    MOSTRAR "PROCESSING FINANCIAL SETTLEMENT"
LOGICA
    // Automatically transpiled by NeuroCOBOL Bridge V3.0
FIN PROGRAMA
```

---

## ⚡ Running the Transpiler Tool

```bash
python HERRAMIENTAS/legacy_cobol_bridge.py
```
