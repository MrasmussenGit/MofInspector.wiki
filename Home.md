
# MofInspector

> Inspect and compare DISA STIG/DSC **MOF** files quickly—with rule-centric insights, instance previews, and side‑by‑side differences.

MofInspector is a lightweight WPF desktop tool ( .NET 8, Windows ) that:
- **Parses MOF files** into *Rules* (derived from `ResourceID` tokens) and *Instances*.
- **Inspects** a single MOF: browse rules, show details, filter to *skipped* rules, and display contributing instances.
- **Compares** two MOFs: highlights **matches**, **differences**, and **missing** rules with grouped categories and a drill‑down details view.

---

## Quick Start

1. **Download/Build** the app (see *Getting Started*).
* * Optionally, the x64 executable is available in the release section of the project.
2. Launch **MofInspector** → choose **Inspect MOF** or **Compare**.
3. For **Inspect**:
   - Open a `.mof` file → browse the *Rules* tree → select a rule to see details and contributing instances.
4. For **Compare**:
   - Select **File 1** and **File 2** → click **Compare** → filter by Differences/Missing/Matches → double‑click a row for per‑rule detail.

---

## Why MofInspector?

- **Rule-centric view** ensures you focus on *policy items* (e.g., `V-218743.a`) rather than raw instance blocks.
- **Noise reduction**: “Skipped” detection and category grouping surface the most relevant deltas.
- **Actionable diffs**: Property-level differences, with raw text fallback when parsing is incomplete.

---

## Navigation

- ./Getting-Started
- ./Using-MofInspector
- [How It Works](./How-It-Works)
ing-and-FAQ
- ./Contributing

---
