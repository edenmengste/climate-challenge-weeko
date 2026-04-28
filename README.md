# Climate Challenge Weeko

This repository contains the starter setup for the Climate Challenge Weeko project.

## Environment setup

Choose one of the following options.

### Option A: venv (recommended for this repo)

1. Create the virtual environment:

   python -m venv venv

2. Activate it:

   Windows (PowerShell): .\venv\Scripts\Activate.ps1
   Windows (cmd): .\venv\Scripts\activate.bat
   macOS/Linux: source venv/bin/activate

3. Install dependencies:

   pip install -r requirements.txt

### Option B: conda

1. Create the environment:

   conda create -n climate-challenge python=3.10

2. Activate it:

   conda activate climate-challenge

3. Install dependencies:

   pip install -r requirements.txt

## Notes

- Always activate your environment before installing packages.
- NASA data should never be committed; keep it in the data/ folder.
