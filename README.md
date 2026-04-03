# Kali Linux pro Android (bez rootu) 🐉

Opravený **NetHunter** instalátor pro Termux — funguje na první pokus, bez ručních workaroundů.

> 💡 Hledáš pokročilou verzi s `proot-distro` integrací a tool wrappery? → [branch `proot`](../../tree/proot)

---

## Co je opraveno oproti originálu

| Problém | Originál | Oprava |
|---------|----------|--------|
| `apt upgrade -y` rozbíjí Termux | ✗ Spouští se vždy | ✓ Odstraněno |
| `apt update` uvnitř Kali nefunguje | ✗ HTTP redirector (`http.kali.org`) | ✓ Přímý HTTPS mirror (`kali.download`) |
| DNS nefunguje v prootu | ✗ Dědí host resolv.conf | ✓ Google DNS (8.8.8.8) |
| Otravný MOTD banner | ✗ Zobrazuje se pokaždé | ✓ Potlačen (.hushlogin) |

---

## Požadavky

- Android telefon (arm64 nebo armhf, **bez rootu**)
- [Termux](https://f-droid.org/packages/com.termux/) z **F-Droid** (ne Google Play)

---

## Instalace krok za krokem

### 1. Otevři Termux a aktualizuj balíčky

```bash
pkg update && pkg upgrade -y
```

### 2. Stáhni opravený instalátor

```bash
pkg install -y git
git clone https://github.com/zombiegirlcz/kali_for_android_not_root.git
cd kali_for_android_not_root
```

### 3. Spusť instalaci

```bash
chmod +x install-nethunter-termux
./install-nethunter-termux
```

Zvol variantu (nano/minimal/full) a počkej na stažení a extrakci rootfs.

### 4. Hotovo!

```bash
nethunter             # Spustit jako kali user
nethunter -r          # Spustit jako root
nh                    # Zkratka pro nethunter
```

---

## Použití

| Příkaz | Popis |
|--------|-------|
| `nethunter` | Přihlášení jako kali user |
| `nethunter -r` | Přihlášení jako root |
| `nh` | Zkratka pro nethunter |
| `nethunter kex passwd` | Nastavit KeX heslo (pro GUI) |
| `nethunter kex start` | Spustit GUI (VNC) |
| `nethunter kex stop` | Zastavit GUI |

### Uvnitř Kali — první kroky

```bash
apt update && apt upgrade -y
apt install -y kali-tools-top10   # nebo jen: apt install nmap
```

---

## Branches

| Branch | Popis |
|--------|-------|
| **`main`** | Opravený originální `install-nethunter-termux` — jednoduchá instalace |
| **`proot`** | Pokročilá verze: `proot-distro` integrace + 59 tool wrapperů přímo v Termuxu |

---

## Známá omezení

- Běží přes **proot** (user-space emulace), ne skutečný chroot
- Některé nástroje potřebující raw sockety/kernel moduly nebudou fungovat bez rootu
- proot přidává mírný výkonový overhead

---

## Licence

MIT
