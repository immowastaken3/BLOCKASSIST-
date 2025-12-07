# 🚀 BlockAssist AI Learning Agent



> **Official Documentation:** For platform-specific setup guides, in-depth model training walkthroughs, and instructions for uploading to Hugging Face and the Gensyn Testnet, please visit our [official documentation](https://docs.gensyn.ai/testnet/blockassist).

## 💡 Project Overview
**BlockAssist** is an innovative **AI assistant** designed to learn from a user's actions within the Minecraft environment. The assistant starts with only base game command knowledge. As you collaborate with it to construct a rotating set of curated structures (including cottages, towers, domes, and docks), the agent learns directly from your gameplay. This project serves as an early demonstration of **assistance learning**—a novel method for aligning AI agents to human preferences across various domains.

## 🎯 Contribution Goals

To contribute and help train superior assistant models:
1.  **Complete the Setup:** Follow the installation guide below.
2.  **Play Episodes:** Finish the designated building goals in Minecraft as quickly as possible.
3.  **Share Your Progress:** Post your gameplay videos, statistics, and Hugging Face uploads on Discord and X to engage with the community.
4.  **Track Your Rank:** Monitor your participation and performance on the [leaderboard](https://docs.gensyn.ai/testnet/leaderboard).

> **Note:** A personal copy of Minecraft is **not required**. BlockAssist includes a free, built-in version for gameplay.

You can view the current list of training and testing structures in `data/craftassist/houses/README.md`.

***

## ⚙️ Installation Instructions

Run these commands **only once** per machine.

### 💻 1. Core Setup (macOS & Linux)

| Step | Action | macOS Command | Linux Command |
| :--- | :--- | :--- | :--- |
| **Clone Repo** | Get the source code. | `git clone https://github.com/gensyn-ai/blockassist.git` | `git clone https://github.com/gensyn-ai/blockassist.git` |
| **Navigate** | Enter the project directory. | `cd blockassist` | `cd blockassist` |
| **Install Java** | Install Java 1.8.0_152 using the setup script. | `./setup.sh` | `./setup.sh` |

### 🐍 2. Python Environment Setup

We recommend using `pyenv` for managing Python versions.

#### **macOS Specific Steps**
1.  **Install `pyenv`**: (Assumes Homebrew is installed)
    ```bash
    brew update
    brew install pyenv
    ```
2.  **Install Python 3.10**:
    ```bash
    pyenv install 3.10
    ```
3.  **Install Dependencies**:
    ```bash
    pyenv exec pip install psutil readchar rich
    ```

#### **Linux Specific Steps**
1.  **Install `pyenv`**:
    ```bash
    curl -fsSL [https://pyenv.run](https://pyenv.run) | bash
    ```
    *(Remember to follow pyenv's on-screen instructions for shell configuration and restart your terminal.)*
2.  **Install Python 3.10**:
    ```bash
    sudo apt update
    sudo apt install make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev curl git libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev # Install Python dependencies
    pyenv install 3.10
    ```
3.  **Install Dependencies**:
    ```bash
    pip install psutil readchar rich
    ```

***

## ▶️ Running BlockAssist

### Start the Program
The script will handle additional dependency installation. Follow any approval prompts.

| Operating System | Command |
| :--- | :--- |
| **macOS** | `pyenv exec python run.py` |
| **Linux** | `python run.py` |

### 🔑 Authentication Prompts
* **Hugging Face Token:** You will be prompted for an API token. Ensure the token you generate has **Write access** permissions.
* **Gensyn Testnet Login:** A browser window (`http://localhost:3000`) will open for you to log in. This step is skipped if you are already logged in.

### 🎮 Gameplay Session
1.  Once Minecraft loads, the Python script will ask you to press **ENTER**.
2.  Switch to the primary Minecraft window (the second window may be minimized on macOS).
3.  Click the window and press **ENTER** to capture your inputs.
4.  Complete the structure goal.
5.  Return to your terminal and press **ENTER** to end the session.

### 💾 Training and Submission
After the session, the collected data will be used to train a model, which is then submitted to **Hugging Face** and Gensyn's smart contract.

**Success Verification:**
* Check your log files (`ls logs`) or monitor in real-time (`tail -f logs/<name>.log`).
* A successful submission will show a log entry similar to:
    ```
    [2025-07-28 05:03:48,955][blockassist.globals][INFO] - Successfully uploaded model to HuggingFace: h-grieve/blockassist-bc-bellowing_pouncing_horse_1753675374 with size 20.00 MB
    ```
* You can also confirm the transaction on the block explorer.

*(Please close any remaining Minecraft windows after the program ends.)*

***

## 🛠️ Configuration and Development

### Configuration Management
BlockAssist uses the **Hydra** framework. You can adjust training parameters either in the `config.yaml` file or by providing command-line arguments.

* `episode_count`: Sets the number of episodes. If $>1$, a new episode starts upon pressing **ENTER** during recording.
* `num_training_iters`: Sets the total number of training iterations across all recorded episodes.

### Linting and Formatting
We utilize **Ruff** for code standards. To fix import formatting, run:
```bash
ruff check --select I --fix .
