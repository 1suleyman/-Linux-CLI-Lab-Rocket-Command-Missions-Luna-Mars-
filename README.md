# 🚀 Linux CLI Lab – Rocket Command Missions (Luna & Mars)

In this lab, I practiced using a **custom command-line utility (`rocket`)** designed to simulate launching space missions.
The exercise reinforced **Linux fundamentals** — directory navigation, command execution, and sequential task automation — while walking through the process of creating and launching two missions: **Luna** (Moon) and **Mars**.

---

## 📋 Lab Overview

**Goal:**

* Understand how to use **custom CLI commands** to simulate real-world task automation
* Launch multiple missions using the **rocket** command suite
* Reinforce shell navigation (`pwd`, `ls`, `mkdir`) and parameterized commands

**Learning Outcomes:**

* Comfortably execute a **sequence of dependent commands** in a Linux terminal
* Understand command **syntax patterns** (`rocket-<action> <mission>`)
* Learn to verify results and statuses using the `rocket-status` and `rocket-ls` commands

---

## 🛠 Step-by-Step Journey

### Step 1 — Verify Rocket CLI Installation

The lab confirmed the **Rocket command suite** was pre-configured.
Tested with:

```bash
rocket-ls
```

✅ The CLI responded correctly, confirming readiness for mission creation.

---

### Step 2 — Create the Luna Mission Directory

Each mission needs its own directory under `/home/bob`.

```bash
pwd
mkdir luna-mission
ls
```

✅ Directory `luna-mission` created successfully.

---

### Step 3 — Create a New Rocket

From the parent directory `/home/bob`, create a new rocket:

```bash
rocket-add luna-mission
```

✅ Rocket **Luna Mission** created successfully.

---

### Step 4 — Start Auxiliary Power

```bash
rocket-start-power luna-mission
```

✅ Auxiliary power initialized.

---

### Step 5 — Switch to Internal Power

```bash
rocket-internal-power luna-mission
```

✅ Internal power activated.

---

### Step 6 — Initiate Auto Sequence

```bash
rocket-start-sequence luna-mission
```

✅ Auto sequence started.

---

### Step 7 — Start the Main Engine

```bash
rocket-start-engine luna-mission
```

✅ Engine ignition successful.

---

### Step 8 — Initiate Lift-off

```bash
rocket-lift-off luna-mission
```

✅ Luna mission lift-off confirmed.

---

### Step 9 — Check Mission Status

```bash
rocket-status luna-mission
```

✅ Launch status: **Success**

---

### Step 10 — Repeat for Mars Mission

Created and launched another mission following the same process:

```bash
mkdir mars-mission
rocket-add mars-mission
rocket-start-power mars-mission
rocket-internal-power mars-mission
rocket-start-sequence mars-mission
rocket-start-engine mars-mission
rocket-lift-off mars-mission
rocket-status mars-mission
```

✅ Mars mission successfully launched.

---

### Step 11 — List All Missions

```bash
rocket-ls
```

Output shows:

```
luna-mission  SUCCESS
mars-mission  SUCCESS
Total missions: 2
```

✅ Both missions completed successfully.

---

## 🧠 Key Concepts Reinforced

| Concept               | Description                                                       |
| --------------------- | ----------------------------------------------------------------- |
| **Command syntax**    | Consistent pattern `rocket-<action> <mission>`                    |
| **Parameter passing** | Using mission names as arguments for each command                 |
| **Task automation**   | Executing sequential steps to simulate a workflow                 |
| **Verification**      | Using `rocket-status` and `rocket-ls` to confirm results          |
| **File management**   | Creating mission directories with `mkdir` and confirming via `ls` |

---

## 🧩 Sample Command Flow

```
[ User CLI ]
     │
     ├── mkdir <mission>
     ├── rocket-add <mission>
     ├── rocket-start-power <mission>
     ├── rocket-internal-power <mission>
     ├── rocket-start-sequence <mission>
     ├── rocket-start-engine <mission>
     ├── rocket-lift-off <mission>
     └── rocket-status <mission>
```

🛰️ *Repeatable automation pattern for each new mission.*

---

## 💡 Notes / Tips

* The lab emphasizes **command consistency** and **logical ordering** — each step depends on the previous one.
* Useful analogy: think of `rocket-add` like **deploying** a new project, `rocket-start-engine` like **booting services**, and `rocket-lift-off` as **going live**.
* When running multiple missions, always ensure you’re in the correct parent directory (`/home/bob`).

---

## ✅ Summary Commands

| Action                | Command Example                      |
| --------------------- | ------------------------------------ |
| Create mission folder | `mkdir luna-mission`                 |
| Add rocket            | `rocket-add luna-mission`            |
| Start power           | `rocket-start-power luna-mission`    |
| Switch power          | `rocket-internal-power luna-mission` |
| Auto sequence         | `rocket-start-sequence luna-mission` |
| Start engine          | `rocket-start-engine luna-mission`   |
| Lift-off              | `rocket-lift-off luna-mission`       |
| Check status          | `rocket-status luna-mission`         |
| List all missions     | `rocket-ls`                          |

---

### 🏁 End of Lab

Successfully launched **two rockets** — Luna and Mars — with both missions achieving `SUCCESS` status.
This lab was a fun and memorable exercise in **Linux CLI mastery, process sequencing, and task automation**.
