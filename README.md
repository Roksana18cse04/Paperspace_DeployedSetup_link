

### Step-by-Step Guide to Set Up SSH, GitHub, and Run a FastAPI Project

#### **Step 1: Generate SSH Key on Local PC**
1. **Open a terminal** (PowerShell, Command Prompt, or Git Bash on Windows).
2. Run the following command to generate an Ed25519 SSH key:
   ```bash
   ssh-keygen -t ed25519 -C "hair-color-matcher" -f "C:\Users\Roksana Akter\.ssh\hair-color-matcher"
   ```
   - `-t ed25519`: Specifies the key type (Ed25519 is secure and modern).
   - `-C "hair-color-matcher"`: Adds a comment to identify the key.
   - `-f "C:\Users\Roksana Akter\.ssh\hair-color-matcher"`: Specifies the file path for the key.

   **Output**: This creates two files:
   - `C:\Users\Roksana Akter\.ssh\hair-color-matcher` (private key)
   - `C:\Users\Roksana Akter\.ssh\hair-color-matcher.pub` (public key)

3. When prompted, press Enter to skip setting a passphrase (or set one for extra security).

#### **Step 2: Copy the Public SSH Key**
1. Display the public key:
   ```bash
   type "C:\Users\Roksana Akter\.ssh\hair-color-matcher.pub"
   ```
   - This outputs the public key (e.g., `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... hair-color-matcher`).
2. Copy the output to your clipboard.

#### **Step 3: Add SSH Key to GitHub**
1. Log in to your GitHub account (e.g., `Roksana18cse04`).
2. Go to **Settings** > **SSH and GPG keys** > **New SSH key** or **Add SSH key**.
3. Paste the public key from Step 2 into the "Key" field.
4. Give it a title (e.g., `hair-color-matcher`).
5. Click **Add SSH key**.

#### **Step 4: Set Up SSH on Local PC**
1. Start the SSH agent:
   ```bash
   eval "$(ssh-agent -s)"
   ```
   - This starts the SSH agent and outputs a process ID (e.g., `Agent pid 34359`).
2. Add your private key to the SSH agent:
   ```bash
   ssh-add "C:\Users\Roksana Akter\.ssh\hair-color-matcher"
   ```
3. Verify the key is loaded:
   ```bash
   ssh-add -l
   ```
   - You should see your key’s fingerprint.

#### **Step 5: Configure SSH for Remote Machine**
1. **Install Remote - SSH Extension in VS Code**:
   - Open VS Code.
   - Go to Extensions (Ctrl+Shift+X).
   - Search for **Remote - SSH** and install it.

2. **Add Remote Host to SSH Config**:
   - Press `F1`, type `Remote-SSH: Add New SSH Host`.
   - Enter:
     ```bash
     ssh paperspace@65.49.81.20
     ```
   - Select the SSH config file to update: `C:\Users\Roksana Akter\.ssh\config`.
   - Edit the config file (`C:\Users\Roksana Akter\.ssh\config`) to include:
     ```bash
     Host hair-color-matcher-paperspace
         HostName Server_ip(eg.65.49.81.20)
         User paperspace
         IdentityFile C:\Users\Roksana Akter\.ssh\hair-color-matcher
         IdentitiesOnly yes
     ```

#### **Step 6: Copy SSH Key to Remote Machine**
1. Copy the private key to the remote machine:
   - Connect to the remote machine via VS Code (`F1` > `Remote-SSH: Connect to Host` > `hair-color-matcher-paperspace`) or use a terminal:
     ```bash
     ssh paperspace@65.49.81.20
     ```
   - Create the `.ssh` directory if it doesn’t exist:
     ```bash
     mkdir -p ~/.ssh
     ```
   - Open the private key file on the remote machine:
     ```bash
     nano ~/.ssh/hair-color-matcher
     ```
   - On your local PC, display the private key:
     ```bash
     type "C:\Users\Roksana Akter\.ssh\hair-color-matcher"
     ```
     Example output:
     ```
     -----BEGIN OPENSSH PRIVATE KEY-----
     b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAAAMwAAAAtzc2gtZW
     ...
     -----END OPENSSH PRIVATE KEY-----
     ```
   - Copy the private key, paste it into `nano`, save (Ctrl+O, Enter), and exit (Ctrl+X).
2. Set correct permissions on the remote machine:
   ```bash
   chmod 600 ~/.ssh/hair-color-matcher
   ```

3. Update the remote machine’s SSH config:
   ```bash
   nano ~/.ssh/config
   ```
   Add:
   ```bash
   Host github.com
       HostName github.com
       User git
       IdentityFile ~/.ssh/hair-color-matcher
       IdentitiesOnly yes
   ```
   Save (Ctrl+O, Enter) and exit (Ctrl+X).
4. Set permissions for the config file:
   ```bash
   chmod 600 ~/.ssh/config
   ```
   - If you get `chmod: cannot access '/home/paperspace/.ssh/config': No such file or directory`, ensure the file was created correctly in the previous step.

#### **Step 7: Test SSH Connection to GitHub**
1. On the remote machine, test the connection:
   ```bash
   ssh -T git@github.com
   ```
   - Expected output: `Hi Roksana18cse04! You've successfully authenticated...`

#### **Step 8: Clone GitHub Repository**
1. On the remote machine, clone your repository:
   ```bash
   git clone git@github.com:Roksana18cse04/Hair_Extension.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Hair_Extension
   ```

#### **Step 9: Set Up Python Environment**
1. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   ```
2. Activate the virtual environment:
   ```bash
   source .venv/bin/activate
   ```
3. Install dependencies (if you have a `requirements.txt`):
   ```bash
   pip install -r requirements.txt
   ```
   - Ensure `uvicorn` and `fastapi` are installed:
     ```bash
     pip install uvicorn fastapi
     ```

#### **Step 10: Create a tmux Session**
1. Create a new tmux session:
   ```bash
   tmux new -s fastapi
   ```
2. Run the FastAPI application:
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```
   - Assumes your FastAPI app is in `app/main.py` with an `app` object.
   - The app will be accessible at `http://Server_IP:PORT`.

#### **Step 11: Check GPU Usage**
1. Verify NVIDIA GPU availability:
   ```bash
   nvidia-smi
   ```
   - This displays GPU usage, confirming CUDA is available for your project.

#### **Step 12: Create .env File (Optional)**
1. If your project requires environment variables, create a `.env` file:
   ```bash
   nano .env
   ```
2. Add variables (e.g., API keys, database URLs), save, and exit.
3. Load the `.env` file in your FastAPI app (requires `python-dotenv`):
   ```bash
   pip install python-dotenv
   ```

#### **Step 13: Detach from tmux and Monitor**
1. Detach from the tmux session: Press `Ctrl+B`, then `d`.
2. Reattach later:
   ```bash
   tmux attach -t fastapi
   ```

---

### Notes
- **Error Handling**:
  - If `chmod 600 ~/.ssh/config` fails, ensure the file exists (`ls -l ~/.ssh/`).
  - If `ssh -T git@github.com` fails, verify the SSH key is added to GitHub and the agent is running.
- **Security**:
  - Storing private keys on a remote machine is risky. Consider generating a separate key pair on the remote machine instead.
  - Ensure `~/.ssh/` and its files have strict permissions (`600` for keys, `644` for `config`).
- **FastAPI**:
  - Ensure `app.main:app` matches your project structure. Adjust the path if needed (e.g., `main:app` if `main.py` is in the root).
  - If the server doesn’t start, check for port conflicts or firewall settings on the remote machine.
- **Accessing the App**:
  - If `http://65.49.81.20:8000` is inaccessible, ensure the port is open (`sudo ufw allow 8000`) and the Paperspace machine’s firewall allows external connections.
