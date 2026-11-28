# Day 03 Home Lab Recipe: Testing Docker Dev Server Exposure (Mac + Ubuntu)

A safe, 10-minute lab on your own home Wi-Fi to verify firsthand:
1. How Docker's default `"5173:5173"` port mapping exposes a Vite dev server to every device on your LAN (and bypasses UFW on Ubuntu).
2. How fast another machine on the same Wi-Fi finds it with `nmap` and `curl`.
3. How `"127.0.0.1:5173:5173"` shuts down LAN exposure immediately—and how to access it safely from your second laptop via SSH port forwarding.

> **Recommended setup:** Run **Docker on the Ubuntu laptop (Laptop A)** and probe from the **Mac (Laptop B)** (or vice versa—commands for both OSes are included below). Running Docker on Ubuntu also lets you see the Docker-bypasses-UFW gotcha firsthand.

---

## Step 1: Create a Disposable Vite + Docker Lab (Laptop A)

Create a temporary folder (outside any real project) with a fake `.env` file and a minimal Vite app:

```bash
mkdir -p ~/vite-lab && cd ~/vite-lab
```

Create `package.json`:

```json
{
  "name": "vite-lan-lab",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0 --port 5173"
  },
  "devDependencies": {
    "vite": "^6.4.6"
  }
}
```

Create `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Vite LAN Lab</title>
  </head>
  <body>
    <h1>Vite Dev Server Lab</h1>
  </body>
</html>
```

Create a **dummy** `.env` file (never use real secrets in a lab):

```bash
echo 'FAKE_API_KEY=lab-demo-not-a-real-secret' > .env
```

Create `docker-compose.yml` using the **BAD (exposed)** port mapping first:

```yaml
services:
  vite-lab:
    image: node:22-alpine
    working_dir: /app
    volumes:
      - .:/app
    command: sh -c "npm install && npm run dev"
    ports:
      # BAD: binds to 0.0.0.0 on the host (reachable by every device on your Wi-Fi)
      - "5173:5173"
```

Start the container:

```bash
docker compose up
```

Wait until Vite prints `Local: http://localhost:5173/` and `Network: http://172.x.x.x:5173/`.

---

## Step 2: Check Laptop A's LAN IP & Port Binding (Laptop A)

Open a second terminal on **Laptop A**:

### Find Laptop A's Home Wi-Fi IP

- **On Ubuntu:**
  ```bash
  hostname -I | awk '{print $1}'
  ```
- **On macOS:**
  ```bash
  ipconfig getifaddr en0
  ```

Let's call that IP `<LAPTOP_A_IP>` (for example, `192.168.1.42`).

### Confirm It Is Bound to `0.0.0.0` (All Interfaces)

- **On Ubuntu:**
  ```bash
  ss -tulnp | grep :5173
  # Expected: LISTEN ... 0.0.0.0:5173  (or [::]:5173)
  ```
- **On macOS:**
  ```bash
  lsof -nP -iTCP:5173 -sTCP:LISTEN
  # Expected: *:5173 (LISTEN)
  ```

### Bonus Check on Ubuntu: Watch Docker Bypass UFW

If UFW is enabled on your Ubuntu laptop:

```bash
sudo ufw status
# Even if 5173 is NOT allowed (default incoming = deny), Step 3 will STILL connect!
```

---

## Step 3: Discover & Reach the Dev Server From Laptop B

Now switch to **Laptop B** on the same home Wi-Fi.

### 1. Install `nmap` (if not installed)

- **On macOS:** `brew install nmap`
- **On Ubuntu:** `sudo apt update && sudo apt install -y nmap`

### 2. Scan Your Home Subnet (or Target Laptop A Directly)

Check Laptop B's subnet (e.g., `192.168.1.0/24`) and run a fast dev-port scan:

```bash
# Scan just Laptop A (takes <1 second)
nmap -p 3000,4200,4321,5173,8080 <LAPTOP_A_IP>

# Or scan the whole /24 home Wi-Fi subnet like someone in a coffee shop (~5 seconds)
nmap -p 3000,4200,4321,5173,8080 -T4 --open 192.168.1.0/24
```

You should see `5173/tcp open` reported on `<LAPTOP_A_IP>`.

### 3. Confirm HTTP Reachability

```bash
curl -i "http://<LAPTOP_A_IP>:5173/"
```

You can also open `http://<LAPTOP_A_IP>:5173/` in Laptop B's browser—you'll see **Vite Dev Server Lab** served straight from Laptop A's Docker container.

> **Note:** On patched Vite (`>=6.4.6`), `curl` requests to `/@fs/...` or `.env` return `403` / blocked by default—but the fact that port `5173` answered at all over Wi-Fi proves that any unpatched dev-server bug (like `CVE-2025-30208` or `GHSA-p4f5-76q4-ffq7`) would be immediately reachable across the LAN.

---

## Step 4: Apply the Fix (`127.0.0.1:5173:5173`) & Re-Test

On **Laptop A**, stop the container (`Ctrl+C`) and update `docker-compose.yml`:

```yaml
services:
  vite-lab:
    image: node:22-alpine
    working_dir: /app
    volumes:
      - .:/app
    command: sh -c "npm install && npm run dev"
    ports:
      # GOOD: binds strictly to host loopback only
      - "127.0.0.1:5173:5173"
```

Restart the container:

```bash
docker compose up -d
```

### Verify the Binding on Laptop A

- **On Ubuntu:**
  ```bash
  ss -tulnp | grep :5173
  # Expected: LISTEN ... 127.0.0.1:5173
  ```
- **On macOS:**
  ```bash
  lsof -nP -iTCP:5173 -sTCP:LISTEN
  # Expected: 127.0.0.1:5173 (LISTEN)
  ```

Confirm it still works locally on **Laptop A**:

```bash
curl -I http://localhost:5173/
# Expected: HTTP/1.1 200 OK
```

### Re-Run the Scan From Laptop B

```bash
nmap -p 5173 <LAPTOP_A_IP>
# Expected: 5173/tcp closed (or filtered)

curl --connect-timeout 3 "http://<LAPTOP_A_IP>:5173/"
# Expected: Connection refused / timed out
```

Port `5173` is now invisible to every other machine on the Wi-Fi.

---

## Step 5: Access the Locked-Down Container Safely From Laptop B

When you *actually* want to open Laptop A's dev server from Laptop B **without** exposing it to the Wi-Fi, use **SSH local port forwarding**:

1. Make sure SSH is enabled on **Laptop A**:
   - **Ubuntu:** `sudo apt install -y openssh-server && sudo systemctl enable --now ssh`
   - **macOS:** *System Settings → General → Sharing → Remote Login (On)*
2. From **Laptop B**, open an encrypted tunnel:
   ```bash
   ssh -N -L 5173:127.0.0.1:5173 <LAPTOP_A_USER>@<LAPTOP_A_IP>
   ```
3. On **Laptop B**, open **`http://localhost:5173/`** in your browser.
   - Traffic travels encrypted over SSH to Laptop A's `127.0.0.1:5173`.
   - Every other device on the Wi-Fi still sees port `5173` as closed.

---

## Step 6: Clean Up

When you're done testing, tear down the lab on **Laptop A**:

```bash
cd ~/vite-lab
docker compose down
cd ~ && rm -rf ~/vite-lab
```
