# Matter on WSL2 — Lighting App Demo

Démonstration complète du protocole **Matter** (anciennement CHIP) sur **WSL2** avec un simulateur d'ampoule connectée contrôlé via `chip-tool`.

## 🎯 Objectif

Simuler un appareil Matter (ampoule) et le contrôler avec le chip-tool, entièrement dans WSL2 sous Windows.

---

## 📋 Prérequis

- Windows 10/11 avec **WSL2** (Ubuntu 22.04 recommandé)
- Au moins **20 Go d'espace disque**
- Au moins **8 Go de RAM**

---

## ⚙️ Installation des dépendances

```bash
sudo apt-get update
sudo apt-get install -y git gcc g++ python3 python3-dev python3-pip \
  libssl-dev libdbus-1-dev libglib2.0-dev libavahi-client-dev \
  ninja-build python3-venv python3-setuptools unzip libgirepository1.0-dev \
  libcairo2-dev libreadline-dev pkg-config
```

---

## 📦 Cloner le repo Matter

```bash
git clone --recurse-submodules https://github.com/project-chip/connectedhomeip.git
cd connectedhomeip
```

> ⚠️ Le clone prend du temps (~10 Go). Soyez patient.

---

## 🔧 Build

### 1. Bootstrapper l'environnement

```bash
source scripts/bootstrap.sh
source scripts/activate.sh
```

### 2. Compiler le simulateur d'ampoule

```bash
./scripts/build/build_examples.py \
  --target linux-x64-light \
  build
```

### 3. Compiler le chip-tool (contrôleur)

```bash
./scripts/build/build_examples.py \
  --target linux-x64-chip-tool \
  build
```

---

## 🚀 Utilisation

### Étape 1 — Trouver l'IP WSL2

```bash
ip addr show eth0 | grep "inet "
# Exemple : inet 172.29.46.33/20
```

### Étape 2 — Démarrer le simulateur (Terminal 1)

```bash
rm -f /tmp/chip_kvs /tmp/chip_factory.ini /tmp/chip_config.ini /tmp/chip_counters.ini
./out/linux-x64-light/chip-lighting-app --discriminator 3840 --passcode 20202021
```

Attendre la ligne :
```
[SVR] Server Listening...
```

### Étape 3 — Commissioning (Terminal 2)

```bash
rm -f /tmp/chip_tool_kvs
./out/linux-x64-chip-tool/chip-tool pairing already-discovered 1 20202021 <VOTRE_IP_WSL2> 5540
```

Résultat attendu :
```
[TOO] Device commissioning completed with success
```

### Étape 4 — Contrôle de l'ampoule

```bash
# Allumer/éteindre
./out/linux-x64-chip-tool/chip-tool onoff toggle 1 1

# Lire l'état
./out/linux-x64-chip-tool/chip-tool onoff read on-off 1 1
```

---

## ⚠️ Problèmes connus sur WSL2

### mDNS ne fonctionne pas
WSL2 utilise un réseau NAT isolé — mDNS ne traverse pas. La solution est d'utiliser `already-discovered` avec l'IP directe plutôt que `onnetwork` qui dépend de mDNS.

```bash
# ❌ Ne fonctionne PAS sur WSL2
./chip-tool pairing onnetwork 1 20202021

# ✅ Fonctionne sur WSL2
./chip-tool pairing already-discovered 1 20202021 <IP> 5540
```

### Fenêtre de commissioning expirée
Le simulateur ferme la fenêtre de commissioning après ~15 minutes. Si le commissioning échoue, redémarrez le simulateur et relancez immédiatement.

---

## 📁 Structure du repo

```
matter-wsl2-demo/
├── README.md          # Ce fichier
└── setup.sh           # Script d'installation et de démonstration automatique
```

---

## 🔗 Ressources

- [Matter SDK (connectedhomeip)](https://github.com/project-chip/connectedhomeip)
- [Documentation Matter](https://project-chip.github.io/connectedhomeip/)
- [WSL2 Networking](https://docs.microsoft.com/en-us/windows/wsl/networking)

---

## 👤 Auteur

**fares97203** — [github.com/fares97203](https://github.com/fares97203)
