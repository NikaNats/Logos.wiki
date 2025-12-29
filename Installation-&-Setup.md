## ⚙️ `Installation-&-Setup.md`

### Prerequisites
*   **Python 3.10** or higher.

### 1. Clone the Repository
```bash
git clone https://github.com/nikanats/nikanats-logos.git
cd nikanats-logos
```

### 2. Set up the Environment
It is recommended to use a virtual environment.

```bash
# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Linux/macOS)
source .venv/bin/activate
```

### 3. Install Dependencies
The interpreter relies on `lark` for parsing.

```bash
pip install lark
```

### 4. Running Code
To run a Logos file (`.lg`):

```bash
python logos.py path/to/script.lg
```

To run the **Interactive Confessional** (REPL):

```bash
python logos.py
```