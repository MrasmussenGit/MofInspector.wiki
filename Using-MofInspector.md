---

## 3) Using MofInspector

```markdown
# Using MofInspector

## The Main Menu
- **Inspect MOF** – Explore a **single** MOF file’s rules, details, and instances.
- **Compare** – Analyze **two** MOFs to find matches, differences, and missing rules.
- **Exit** – Close the app.

---

## Inspect MOF

**Path:** *Main → Inspect MOF*

1. Click **Browse…**, select a `.mof` file, then **Load**.
2. The left pane shows a **Rules** tree:
   - Each node is a **Rule ID** (e.g., `V-218743.b`).
   - Color hints: *green/black* = normal, *red* = **IsSkipped**.
3. The right pane shows **Details** for the selected rule:
   - Key–value properties parsed from its contributing `instance` block(s).
   - Below properties, you’ll see repeated **Instance** sections with their fields (e.g., `ClassName`, `Name`, `Path`).

### Tips
- Enable **Show only skipped rules** to audit items explicitly marked to skip.
- Rule count appears on the toolbar after loading.

---

## Compare MOFs

**Path:** *Main → Compare*

1. Pick **File 1** and **File 2**, then click **Compare**.
2. Status line shows progress (“Loading files…”, “Building comparison…”, “Comparison complete.”).
3. Results appear in a **ListView** with columns:
   - **Rule ID** – the policy item identifier(s).
   - **Status** – `Match`, `Different`, `Missing in File 1`, `Missing in File 2`, or `Parsing Error`.
   - **Details** – property-level differences or notes.
4. Use filters:
   - **Show Differences** – only property deltas.
   - **Show Missing** – items that exist in one MOF but not the other.
   - **Show Matches** – identical rules.
   - **Collapse All** – collapse/expand category groups.
5. **Double‑click** a row (or press **Enter**) for the **Rule Details** dialog:
   - Left = File 1; Right = File 2
   - “Rule Properties” (key–value view) and “Contributing Instances” with a **Preview** summary.

### Color Coding
- **Match** rows: Light green
- **Different** rows: Light coral
- **Missing** rows: Light salmon

### Parsing Fallback
If structured properties can’t be fully derived, the app shows **Parsing Error** and a **RawText differs** summary so you can still act.

---

## Keyboard/UX Shortcuts
- **Enter** on a selected compare row → open details
- **Double‑click** row → open details
- Click‑and‑drag the main window’s background to move the frameless window