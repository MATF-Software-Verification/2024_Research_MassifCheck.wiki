# 🔧 How to Use the Application (Detailed Guide)

The application offers **three modes of operation**, depending on whether you want to compile source code, analyze a compiled binary, or load an existing Massif output file.

---

## ✅ 1. Analyze a C/C++ Source File

This is the most complete flow.

### Steps:

1. **Select a `.c` or `.cpp` file**
   - Have ""**Compile C/C++ source file an run massif**"" option active 
   - Click on the **"Load File"** button in the upper section of the window and choose a `C`/`C++` source file.

2. **(Optional) Set Massif Options**
   - Click the **settings icon (⚙️)** in the upper part to configure custom Valgrind Massif options.
   - If not set, **default options** will be used.

3. **Run Execution**
   - Click **"Execute"**
   - The source file will be:
     - Compiled using `gcc` or `g++` inside **WSL**
     - Run through `valgrind --tool=massif` with selected or default options

4. **View Massif Output**
   - After execution, a `massif.out.x` file will appear in the **bottom half** of the UI.
   - Click **"Show Results"** to analyze the output.

5. **(Optional) Set Thresholds for Warnings & Suggestions**
   - Click the **settings icon (⚙️)** in the bottom section to adjust thresholds for:
     - Memory growth detection
     - Heap fragmentation warnings
     - Large or frequent function allocations

---

## ⚙️ 2. Analyze a Precompiled Binary

If you already have a compiled Linux binary (`.out` file), you can analyze it directly:

### Steps:

1. **Select Binary**
   - Have ""**Load binary file and run massif**"" option active
   - Click **"Load File"** and choose a compiled executable.

2. **(Optional) Configure Massif Options**
   - Click the **settings icon (⚙️)** in the upper part to configure custom Valgrind Massif options.
   - If not set, **default options** will be used.

3. **Run Execution**
   - Click **"Execute"**
   - The binary will be executed with Valgrind Massif inside **WSL** with selected or default options

4. **Analyze Output**
   - A generated `massif.out.x` file will appear in the lower section.
   - Click **"Show Results"** to view the analysis.

5. **(Optional) Set Thresholds for Warnings & Suggestions**
   - Click the **settings icon (⚙️)** in the bottom section to adjust thresholds for:
     - Memory growth detection
     - Heap fragmentation warnings
     - Large or frequent function allocations

---

## 📂 3. Load Existing Massif Output

If you already have a `massif.out.x` file from a previous run (via script or other workflow), you can load and analyze it directly.

### Steps:

1. **Click "Load File"** in the **bottom half** of the application.
2. **Select an existing `massif.out.x` file**
3. **(Optional) Configure Thresholds**
   - Click the **settings icon (⚙️)** in the lower section to fine-tune analysis behavior.
4. **Click "Show Results"** to perform analysis and generate insights.

---

## 🔍 Output Features

Regardless of the mode you choose, the output includes:

- 📊 **Heap/Stack memory graphs** over time
- 🧠 **Stabilization detection**
- ⚠️ **Warnings** about:
  - Heap fragmentation
  - Abnormal memory jumps
  - Memory leaks (non-freed memory at exit)
- 🧩 **Function-level analysis**, including:
  - Total memory allocated per function
  - Number of allocations
  - Warnings for large or frequent allocations
- 💡 **Actionable suggestions** based on threshold settings