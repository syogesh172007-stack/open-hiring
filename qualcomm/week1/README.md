# Qualcomm Snapdragon AI Lab - Week 1

## Objective

My goal for Week 1 was to check my laptop's hardware and Python setup, and create a simple Week 1 project log using PowerShell.

## Tools Used

- Python 3.10.22 (Anaconda `torch_gpu` environment)
- Built-in modules: `os`, `platform`, `shutil`, `sys`
- Library: `psutil`
- Jupyter Notebook and Visual Studio Code
- Windows PowerShell

## Work Completed During Week 1

- Created `task1.ipynb` (currently saved in the parent `qualcomm/` folder) to inspect CPU, OS, RAM, disk space, and the Python environment.
- Created `project_log.txt` using PowerShell (originally inside a separate `qualcomm_project/` folder, now moved here so all Week 1 files stay in one folder).
- Saved 3 screenshots showing the notebook outputs and the PowerShell commands.
- No Qualcomm SDK, Snapdragon hardware testing, or AI model benchmarks are done yet.

## Programs or Practical Exercises

All exercises are in [`../task1.ipynb`](../task1.ipynb):

1. CPU core count using `os.cpu_count()` — output: `12` cores.
2. System details using `platform` — output: `Windows`, `AMD64 Family 25 Model 124 Stepping 0, AuthenticAMD`, `AMD64`, Python `3.10.22`.
3. Memory usage using `psutil.virtual_memory()` — output: `15.27 GB` total RAM, `3.59 GB` available, `76.5 %` usage.
4. Disk usage using `shutil.disk_usage("C:/")` — output: `447.43 GB` total, `355.48 GB` used, `91.95 GB` free.
5. Python executable and version using `sys` — output: Anaconda `torch_gpu` (`Python 3.10.22`).

Project log: [`project_log.txt`](./project_log.txt) (created with PowerShell `echo`, so each word appears on its own line reading `Qualcomm Snapdragon AI Lab Week 1 Project Log`).

## Project Folder Structure

```text
qualcomm/
├── README.md
├── task1.ipynb
└── week1/
    ├── README.md
    ├── project_log.txt
    ├── image.png
    ├── image copy.png
    ├── image copy 2.png
    └── evidence                      (empty 0-byte file)
```

## Evidence Screenshots

- [`image.png`](./image.png) — VS Code screenshot showing cells `[1]` (CPU), `[2]` (OS/platform), and `[3]` (RAM) with outputs.
- [`image copy.png`](./image%20copy.png) — Screenshot showing cells `[4]` (disk storage) and `[5]` (Python path and version) with outputs.
- [`image copy 2.png`](./image%20copy%202.png) — PowerShell screenshot showing the commands used to create and view `project_log.txt`.

Note: `evidence` is currently an empty 0-byte file, not a folder. I kept it as it is.

## What I Learned

- How to read basic system and hardware details in Python using `os`, `platform`, `psutil`, `shutil`, and `sys`.
- How to check which exact Python environment a notebook is running (`sys.executable`).
- How to create folders and text files from PowerShell, and noticed that `echo` without quotes puts each word on a new line.

## Plan for Week 2

- Verify whether PyTorch and GPU libraries work inside the `torch_gpu` environment.
- Read about Qualcomm AI Hub / Snapdragon AI workflows and note what can be run on my laptop.
- Try a small basic Python or PyTorch benchmark script and log the results.

[Back to Main README](../../README.md)
