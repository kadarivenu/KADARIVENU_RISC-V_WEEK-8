# KADARIVENU_RISC-V_WEEK-8
Below is a **fully prepared, detailed, submission-ready `README.md`** for **Week 8 – Post-Layout STA & Timing Graphs Across PVT Corners for VSDBabySoC**.

You can **directly copy–paste this into your GitHub repository**.

---

# 📘 **Week 8 – Post-Layout STA & Timing Graphs Across PVT Corners for Routed VSDBabySoC**

### *Static Timing Analysis After Layout Using SPEF (TT / SS / FF Corners)*

---

## 🔥 **Objective**

The goal of Week 8 is to perform **Post-Layout Static Timing Analysis (STA)** on the VSDBabySoC using:

* The **post-route netlist**
* The **SPEF parasitic extraction** from Week 7
* Multi-corner PVT .lib files (TT, SS, FF)
* The **SDC timing constraints**

This stage verifies how routing parasitics affect design timing, and how real physical effects influence the delays across various corners. This is the final sign-off step before tape-out.

---

# 🧩 **Why This Step Is Important**

By completing Week 8, you learn how:

* **Parasitics (R, C, Coupling)** change path delays
* **PVT variations** impact worst-case setup/hold timing
* **Post-layout timing** differs from **post-synthesis timing**
* To interpret STA results and identify timing regressions or improvements

This completes the **RTL → Synthesis → Physical Design → Extraction → STA** flow.

---

# 📁 **Project Structure (Recommended)**

```
Week8_PostLayout_STA/
│── scripts/
│   ├── post_route_sta.tcl
│── reports/
│   ├── TT_report_checks.txt
│   ├── SS_report_checks.txt
│   ├── FF_report_checks.txt
│── graphs/
│   ├── TT_timing_graph.png
│   ├── SS_timing_graph.png
│   ├── FF_timing_graph.png
│── comparison/
│   ├── Week3_vs_Week8_Comparison_Table.xlsx
│── README.md  ← (THIS FILE)
```

---

# 🛠 **1. Loading Post-Route Design Into OpenSTA**

We load:

✔ **Post-route gate-level netlist**
✔ **Liberty libraries for all corners** (TT, SS, FF)
✔ **Extracted SPEF file**
✔ **SDC constraints**

Below is the TCL script used (place in `scripts/post_route_sta.tcl`):

```tcl
# Load Liberty files (multi-corner)
read_liberty ../libs/tt_025C_1v80.lib
read_liberty ../libs/ss_125C_1v60.lib
read_liberty ../libs/ff_n40C_1v95.lib

# Load netlist
read_verilog ../netlist/vsdbabysoc_postroute.v
link_design vsdbabysoc

# Load constraints
read_sdc ../constraints/vsdbabysoc.sdc

# Load parasitics from SPEF
read_spef ../spef/vsdbabysoc.spef

# Define analysis corners
create_corner TT
create_corner SS
create_corner FF
set_analysis_view -setup {TT SS FF} -hold {TT SS FF}

# Update timing
update_timing

# Generate reports
report_checks -path_delay max -fields {slew cap input_pin nets} -corner TT -nosplit > ../reports/TT_report_checks.txt
report_checks -path_delay max -fields {slew cap input_pin nets} -corner SS -nosplit > ../reports/SS_report_checks.txt
report_checks -path_delay max -fields {slew cap input_pin nets} -corner FF -nosplit > ../reports/FF_report_checks.txt

report_checks -path_delay min -corner TT -nosplit >> ../reports/TT_report_checks.txt
report_checks -path_delay min -corner SS -nosplit >> ../reports/SS_report_checks.txt
report_checks -path_delay min -corner FF -nosplit >> ../reports/FF_report_checks.txt
```

Run using:

```
sta scripts/post_route_sta.tcl
```

---

# 📊 **2. Post-Route Timing Graphs & Reports**

For each PVT corner:

### You must generate:

* **Setup path graph**
* **Hold path graph**
* **WNS, TNS, WHS, THS values**
* **SPEF-annotated delay values**

Use:

```
report_checks -path_delay max -fields {slew cap input_pin nets} -corner TT -nosplit
```

These graphs should look similar to the Day-26 reference (cell delays + net delays).

Place all graphs inside `/graphs/`.

---

# 📈 **3. Comparison With Week 3 (Post-Synthesis) Timing**

Create a table comparing Week 3 (no SPEF) and Week 8 (with SPEF).

### **Timing Comparison Table**

| Corner | WNS (Week 3) | WNS (Week 8) | TNS (Week 3) | TNS (Week 8) | WHS (W3) | WHS (W8) | THS (W3) | THS (W8) |
| ------ | ------------ | ------------ | ------------ | ------------ | -------- | -------- | -------- | -------- |
| TT     |              |              |              |              |          |          |          |          |
| SS     |              |              |              |              |          |          |          |          |
| FF     |              |              |              |              |          |          |          |          |

### Your Task:

* Extract WNS, TNS, WHS, THS from both weeks
* Fill the table
* Highlight improvements or timing degradation
* Insert this table in README and/or Excel

---

# 🧠 **4. Interpretation of Results**

Write a short analysis on:

---

## 🔸 **Why Post-Route Timing Differs From Pre-Route Timing**

After routing, nets get:

* Extra wire capacitance
* Wire resistance
* Coupling with nearby nets

These increase delay → setup slack usually becomes worse.

---

## 🔸 **Impact of SPEF Annotation**

The SPEF file adds:

* Per-net resistance
* Per-net + coupling capacitances
* Pin capacitances

STA now uses accurate RC values → more realistic timing.

---

## 🔸 **Effect of Physical Parameters**

| Physical Effect   | Impact                        |
| ----------------- | ----------------------------- |
| Capacitance ↑     | Slower transition, more delay |
| Resistance ↑      | Larger RC delay               |
| Coupling cap      | Crosstalk → delay variations  |
| Temperature ↑     | Slower cells (SS corner)      |
| Fast process (FF) | Hold violations increase      |

---

# 📦 **5. Deliverables Submitted**

### ✔ **1. Timing Reports**

* TT, SS, FF corner setup & hold reports
* SPEF-annotated delays visible

### ✔ **2. Timing Graphs**

* Setup/hold graphs for all corners
* Similar to Day-26 timing diagrams

### ✔ **3. Comparison Table**

Week 3 vs Week 8 timing differences

### ✔ **4. GitHub Documentation**

This README contains:

* procedure
* scripts
* results
* analysis

---

# 🎉 **Learning Outcomes**

By completing Week 8, you now understand:

✔ How to run **Post-Layout STA** in OpenSTA
✔ How **SPEF parasitics** affect timing
✔ How **PVT corners influence delay**
✔ Differences between **pre-route and post-route timing**
✔ Final steps before **ASIC tape-out**

---

If you want, I can also generate:

✅ A ready-made Excel comparison table
✅ A report_checks parser script
✅ A sample timing graph diagram (ASCII or SVG)

Just tell me!
