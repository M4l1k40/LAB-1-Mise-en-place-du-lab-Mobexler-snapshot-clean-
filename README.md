# Write-up — Installation Mobexler & Connexion Genymotion via ADB

> **Environnement :** VM Linux (Mobexler) + Genymotion sur hôte Windows  
> **Outils :** ADB · Réseau Host-Only · Pentest Mobile  
> **Date :** 2026-05-02

---

## Table des matières

- [1. Introduction](#1-introduction)
- [2. Environnement & Prérequis](#2-environnement--prérequis)
  - [2.1 Configuration réseau de Mobexler](#21-configuration-réseau-de-mobexler)
  - [2.2 Test de connectivité](#22-test-de-connectivité)
- [3. Connexion ADB — Genymotion](#3-connexion-adb--genymotion)
  - [3.1 Architecture de la connexion](#31-architecture-de-la-connexion)
  - [3.2 Récupération de l'IP du device](#32-récupération-de-lip-du-device)
  - [3.3 Connexion ADB](#33-connexion-adb)
- [4. Troubleshooting](#4-troubleshooting)
- [5. Conclusion](#5-conclusion)

---

## 1. Introduction

Ce write-up documente les étapes suivies pour configurer **Mobexler** (distribution Linux spécialisée en pentest mobile) et établir une connexion avec un émulateur **Genymotion** depuis l'hôte Windows via **ADB**.

| Composant | Rôle |
|---|---|
| Mobexler VM | Distribution Linux dédiée au pentest mobile (VMware/VirtualBox) |
| Genymotion | Émulateur Android basé sur VirtualBox, installé sur l'hôte Windows |
| ADB | Android Debug Bridge — communication avec le device Android |
| Réseau Host-Only | Interface réseau isolée pour la communication VM ↔ émulateur |

---

## 2. Environnement & Prérequis

### 2.1 Configuration réseau de Mobexler
<img width="802" height="472" alt="image" src="https://github.com/user-attachments/assets/ff937fbb-2f88-4597-b189-54e020527c52" />

```bash
$ ip a
```

```
1: lo — 127.0.0.1/8 (loopback)
2: ens33 — 192.168.96.152/24   ← interface principale (DHCP)
3: ens34 — pas d'IP assignée
4: docker0 — 172.17.0.1/16 (Docker, état DOWN)
```

```bash
$ ip route
```
<img width="735" height="129" alt="image" src="https://github.com/user-attachments/assets/9f36dd8e-426d-4736-9dbe-baabd04e673d" />

```
default via 192.168.96.2 dev ens33 proto dhcp metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
192.168.96.0/24 dev ens33 proto kernel scope link src 192.168.96.152 metric 100
```

### 2.2 Test de connectivité

```bash
$ ping -c 2 8.8.8.8
```

```
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=36.5 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=128 time=39.0 ms

--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss
```

```bash
$ ping -c 2 google.com
```

```
PING google.com (216.58.204.206) 56(84) bytes of data.
64 bytes from lcmadb-ah-in-f14.1e100.net: icmp_seq=1 ttl=128 time=41.6 ms
64 bytes from lcmadb-ah-in-f14.1e100.net: icmp_seq=2 ttl=128 time=40.1 ms

--- google.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss
```

> ⚠️ **Erreur rencontrée :** lors du premier test, une virgule a été utilisée à la place d'un point :
> ```bash
> ping -c 2 8.8,8.8   # ❌ → ping: 8.8,8.8: Name or service not known
> ping -c 2 8.8.8.8   # ✅ correct
> ```

**✅ Point de contrôle**
- [x] La VM Mobexler obtient une IP via DHCP (`192.168.96.152`)
- [x] Passerelle `192.168.96.2` joignable
- [x] Internet accessible — 0% packet loss sur 8.8.8.8 et google.com
<img width="807" height="409" alt="image" src="https://github.com/user-attachments/assets/c0514dbb-fd68-4625-ad22-248d6d75c0cb" />

---

## 3. Connexion ADB — Genymotion

### 3.1 Architecture de la connexion

Genymotion crée une interface réseau **Host-Only** via VirtualBox. Le device Android est accessible sur une IP de la plage `192.168.x.x` sur le port **5555**.

```
[Hôte Windows]
    └── Genymotion (device Android @ 192.168.243.101:5555)
    └── Android Studio Emulator (emulator-5554)

[VM Mobexler]
    └── ens33 @ 192.168.96.152
    └── ADB → 192.168.243.101:5555
```

### 3.2 Récupération de l'IP du device

**Méthode 1 — Interface Genymotion**

L'IP est affichée directement dans la barre de titre ou les paramètres du device démarré.

**Méthode 2 — Depuis l'hôte Windows (PowerShell)**

```powershell
ipconfig | findstr 192.168
```

**Méthode 3 — ADB shell**

```bash
adb shell ip addr show eth0
# ou
adb shell ip route
```

> 💡 **IP par défaut Genymotion :** `192.168.56.101` (réseau Host-Only VirtualBox `vboxnet0`). Le port ADB est toujours `5555`.

### 3.3 Connexion ADB

Depuis l'hôte Windows (PowerShell, répertoire du projet Android Studio) :

```powershell
PS C:\Users\lenovo\AndroidStudioProjects\app> adb connect 192.168.243.101:5555
already connected to 192.168.243.101:5555

PS C:\Users\lenovo\AndroidStudioProjects\app> adb devices
List of devices attached
192.168.243.101:5555    device
emulator-5554           device
```

Le device Genymotion est connecté et listé aux côtés de l'émulateur Android Studio.

**✅ Point de contrôle**
- [x] `adb connect` réussit (`already connected` = connexion déjà active)
- [x] `adb devices` liste 2 devices : Genymotion + émulateur Android Studio
- [x] Device Genymotion accessible sur `192.168.243.101:5555`
<img width="997" height="240" alt="image" src="https://github.com/user-attachments/assets/92c76449-3e93-4b2f-9b73-ed1a820b75f9" />

---

## 4. Troubleshooting

| Problème | Cause | Solution |
|---|---|---|
| `ping: Name or service not known` | Virgule au lieu d'un point dans l'IP | Corriger : `ping -c 2 8.8.8.8` |
| `adb connect` refusé | Port 5555 non ouvert ou device éteint | Vérifier que Genymotion est démarré |
| `adb devices` vide | ADB server non démarré | Lancer : `adb start-server` |
| `ens34` sans IP | Interface non configurée (DHCP absent) | Configurer manuellement ou ignorer |
| DNS KO mais ping IP OK | `/etc/resolv.conf` vide ou incorrect | `echo "nameserver 8.8.8.8" \| sudo tee /etc/resolv.conf` |

---

## 5. Conclusion

L'environnement de pentest mobile est opérationnel :

- ✅ VM Mobexler connectée à Internet (DNS + IP)
- ✅ ADB connecté à l'émulateur Genymotion (`192.168.243.101:5555`)
- ✅ 2 devices disponibles simultanément (Genymotion + Android Studio)

