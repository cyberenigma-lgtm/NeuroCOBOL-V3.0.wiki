# 📖 Language Reference — NeuroCOBOL V3.0

## 📌 Syntax Structure & Keywords

NeuroCOBOL V3.0 programs consist of clear structural blocks (`PROGRAM`, `DATA`, `LOGIC`, `END`) designed for business logic readability and auditability.

---

## 🟦 1. Structural Blocks

```neurocobol
PROGRAM FinancialAudit
    DATA
        DEFINE ACCOUNT_BALANCE AS NUMBER COMPRESSED 9(12)V99
        DEFINE CLIENT_NAME AS STRING SIZE 50
    LOGIC
        SHOW "Processing Account Balance Verification..."
END PROGRAM
```

- **`PROGRAM [Name]`**: Registers the program as a citizen process in **NeuroBUS**.
- **`DATA`**: Declaration block for variables and compressed BCD memory structures.
- **`LOGIC`**: Execution block containing control flow and system actions.
- **`END`**: Closes process scope and triggers deterministic memory deallocation.

---

## 🟩 2. High-Precision BCD Arithmetic (`COMP-3`)

```neurocobol
DEFINE TRANSACTION_AMOUNT AS NUMBER COMPRESSED 9(10)V99
```
- **`COMP-3`**: Formats data using Binary Coded Decimal (BCD) 18-digit exact precision, eliminating IEEE-754 floating-point rounding errors in banking and insurance modules.

---

## 🟧 3. Declarative Glass UI (`NXG V2`)

```neurocobol
WINDOW MainWindow AT (100,100) SIZE (800,600) COLOR #00F2FF
    PANEL AT (10,40) SIZE (780,550)
        FIELD ClientInput AS TEXT
        BUTTON "Execute Transaction" ON CLICK
            SHOW "Executing BCD Financial Settlement..."
        END_BUTTON
    END_PANEL
END_WINDOW
```

---

## 🟪 4. Cognitive AI Swarm Directives

- **`AGENT [Name] HEMISPHERE [LEFT|RIGHT]`**: Assigns a micro-agent to Left-Brain (Logic/AST) or Right-Brain (Creative/Audio) queue.
- **`EVALUATE HYPOTHESIS [Name]`**: Evaluates System 2 CoT structured hypotheses.
- **`VECTOR SEARCH [Query] TOP_K [N]`**: Sub-millisecond SIMD k-NN similarity search.
- **`ACTIVATE SIMD DVTRGAS30`**: Engages AVX2/FMA vector hardware acceleration.
