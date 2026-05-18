# GDPR, Green Data, and EU AI Act Labs

Practice core compliance, sustainability, and AI-governance concepts through three hands-on Jupyter notebooks. The material is designed for learning and discussion: each notebook combines short legal/compliance explanations with small Python examples you can run and modify locally.

## What this repository covers

- **GDPR basics:** lawful processing, Article 5 principles, accountability, and data-subject rights.
- **Green data practices:** ways to think about energy use, storage, transfer, and efficient ML workflows.
- **EU AI Act readiness:** risk categories, role-based obligations, traceability, and documentation patterns.

## Notebook guide

- [`01_GDPR_Principles.ipynb`](01_GDPR_Principles.ipynb)
  Learn the key GDPR actors, lawful bases, Article 5 principles, and common controls such as minimization, retention, and audit logging.
- [`02_GreenData_Practices.ipynb`](02_GreenData_Practices.ipynb)
  Explore simple estimators and examples for carbon-aware computing, data-efficiency choices, storage/transfer tradeoffs, and sustainable ML thinking.
- [`03_EU_AI_Act.ipynb`](03_EU_AI_Act.ipynb)
  Review the EU AI Act timeline, prohibited and high-risk use cases, provider/deployer responsibilities, and the relationship between the AI Act and GDPR.


## Setup

Create a virtual environment and install the notebook dependencies.

### macOS or Linux

```bash
# optional if you use pyenv
pyenv local 3.11.3

python -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
### **`Windows`**:

For `PowerShell`:

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For `Git Bash`:

```bash
pyenv local 3.11.3

python -m venv .venv
source .venv/Scripts/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```
