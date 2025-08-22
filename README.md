#  Blockcast Beacon Node — Beginner’s Guide

This guide explains how to install and run a **Blockcast Beacon Node** from scratch.  
No prior Docker knowledge required.

---

## 1. Server Requirements
- **OS:** Ubuntu 20.04 / 22.04
- **Minimum specs:**
  - 2 CPU
  - 4 GB RAM
  - 20 GB SSD
  - Stable internet connection

Update your packages:
```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Install Docker + Docker Compose
Install required packages:
```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

Add Docker’s GPG key and repo:
```bash
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu   $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker:
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Check:
```bash
docker --version
docker compose version
```

---

## 3. Get docker-compose.yml
Clone the official repo:
```bash
git clone https://github.com/Blockcast/beacon-docker-compose.git
cd beacon-docker-compose
```

Or use the `docker-compose.yml` included in this repository.

---

## 4. Start Services
Run:
```bash
docker compose up -d
```

Check:
```bash
docker compose ps
```

You should see 4 services:
- blockcastd
- beacond
- control_proxy
- watchtower

---

## 5. Generate Keys
```bash
docker compose exec blockcastd blockcastd init
```

You will receive:
- **Hardware ID** (unique identifier of your node)  
- **Challenge Key** (public Solana-format key)  
- **Register URL** (used to register on the portal)  

 Your private key is stored at:
```
~/.blockcast/certs/gw_challenge.key
```
Backup this file safely! Without it, you cannot prove ownership of your node.

---

## 6. Register Your Node
1. Open the `Register URL` in Chrome.  
2. Allow **location access** (or override with DevTools → Sensors → Custom Location).  
   Example: Frankfurt  
   - Latitude: `50.1109`  
   - Longitude: `8.6820`  
3. Complete the registration on [app.blockcast.network](https://app.blockcast.network).

---

## 7. Verify Node Status
Logs:
```bash
docker compose logs -f blockcastd
docker compose logs -f beacond
```

Look for lines like:
```
bootstrapped GW <UUID>
mconfigs updated successfully
successfully connected to cloud 'dispatcher' service
```

On the portal, the status will change from **Offline** → **Online** (may take 5–15 minutes).

---

## 8. Useful Commands
List containers:
```bash
docker ps
```

Stop services:
```bash
docker compose down
```

Restart services:
```bash
docker compose up -d
```

View logs:
```bash
docker compose logs -f blockcastd
```

---

Congrats! Your Blockcast Beacon Node is now running and registered.

##  Tags
#Blockcast #Beacon #Docker #Crypto #Web3 #Node #Guide #Blockchain #Validator
