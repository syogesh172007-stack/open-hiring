# Open Hiring — Week 1 Challenge Repository

A structured repository tracking Week 1 foundational progress, Jupyter notebooks, logs, and screenshot evidence across three hiring/hackathon preparation tracks:

1. **Google Cloud AI Hackathon** — [`cloud/`](./cloud/README.md)
2. **Flipkart GRiD** — [`flipkart/`](./flipkart/README.md)
3. **Qualcomm Snapdragon AI Lab** — [`qualcomm/`](./qualcomm/README.md)

---

## Repository Structure

```text
OPEN HIRING/
├── README.md
├── .gitignore
├── cloud/
│   ├── README.md
│   └── week 1/
│       ├── task 1.ipynb
│       ├── Screenshot 2026-12-28 230339.png
│       ├── image.png
│       └── evidence                      (0-byte placeholder file)
├── flipkart/
│   ├── README.md
│   ├── task1.ipynb
│   └── week 1/
│       ├── image.png
│       └── evidence                      (0-byte placeholder file)
├── qualcomm/
│   ├── README.md
│   ├── task1.ipynb
│   └── week1/
│       ├── image.png
│       ├── image copy.png
│       ├── image copy 2.png
│       └── evidence                      (0-byte placeholder file)
└── qualcomm_project/
    └── project_log.txt
```

> **Note:** Local Anaconda/Jupyter metadata (`anaconda_projects/` and `.ipynb_checkpoints/`) is excluded via `.gitignore` and not committed.

---

## Challenge Summary (Week 1)

| Challenge | Documentation | Notebook | Screenshots | Project Log | Current Status |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Google Cloud AI Hackathon** | [`cloud/README.md`](./cloud/README.md) | `cloud/week 1/task 1.ipynb` | 2 | None | Foundational Python exercises executed; no cloud/GCP code or `evidence/` directory yet |
| **Flipkart GRiD** | [`flipkart/README.md`](./flipkart/README.md) | `flipkart/task1.ipynb` | 1 | None | Basic Python list/loop exercises executed; no GRiD-specific solution or `evidence/` directory yet |
| **Qualcomm Snapdragon AI Lab** | [`qualcomm/README.md`](./qualcomm/README.md) | `qualcomm/task1.ipynb` | 3 | `qualcomm_project/project_log.txt` | System/environment inspection and PowerShell log completed; no Snapdragon SDK/AI model code yet |

---

## Important Notes on Evidence & Organization

- In all three Week 1 folders (`cloud/week 1/`, `flipkart/week 1/`, and `qualcomm/week1/`), `evidence` currently exists as an **empty 0-byte file** rather than a subdirectory. Existing files have been preserved untouched.
- Screenshot evidence is currently stored directly alongside the Week 1 folder contents.
- For Flipkart GRiD and Qualcomm Snapdragon AI Lab, `task1.ipynb` currently resides in the challenge root directory (`flipkart/task1.ipynb` and `qualcomm/task1.ipynb`) rather than inside the Week 1 subdirectory.
- No challenge tasks beyond the notebooks, screenshots, and log file listed above are claimed as completed.

---

## Technologies Used

- **Language:** Python (`3.10.22` in Anaconda `torch_gpu` environment; `3.14.4` in Flipkart notebook metadata)
- **Notebooks & IDE:** Jupyter Notebook (`.ipynb`), Visual Studio Code
- **Libraries Observed:** Python Standard Library (`os`, `platform`, `shutil`, `sys`), `psutil`
- **Shell & Version Control:** Windows PowerShell, Git, GitHub

---

## Environment & Reproduction

1. Clone this repository:
   ```bash
   git clone https://github.com/syogesh172007-stack/open-hiring.git
   cd open-hiring
   ```
2. Activate a Python 3.10+ environment with Jupyter installed (the Qualcomm notebook also requires `psutil`):
   ```bash
   pip install jupyter psutil
   ```
3. Open any notebook with Jupyter or VS Code to inspect or re-run cells.

---

## Repository URL

<https://github.com/syogesh172007-stack/open-hiring>
