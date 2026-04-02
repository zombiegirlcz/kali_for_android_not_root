# Kali Linux pro Android (bez rootu) 🐉

Jednoduchý installer, který nainstaluje **Kali Linux** do **Termuxu** přes `proot-distro` — bez rootu, bez bloatu.

Na rozdíl od původního NetHunter instalátoru (který stahuje celý proot environment s rozbitými balíčky) tento skript:

- Registruje Kali jako standardní `proot-distro` distribuci
- Spravuje se přes `proot-distro` (login, remove, backup, restore…)
- Stáhne pouze rootfs a nic víc — žádné rozbité závislosti

---

## Požadavky

- Android telefon (arm64 nebo armhf)
- [Termux](https://f-droid.org/packages/com.termux/) nainstalovaný z **F-Droid** (ne z Google Play)

---

## Instalace krok za krokem

### 1. Otevři Termux a aktualizuj balíčky

```bash
pkg update && pkg upgrade -y
```

### 2. Nainstaluj potřebné závislosti

```bash
pkg install -y git proot proot-distro tar xz-utils
```

### 3. Stáhni tento repozitář

```bash
git clone https://github.com/TVOJE_USERNAME/kali_for_android_not_root.git
cd kali_for_android_not_root
```

### 4. Spusť instalaci

**Varianta A — Stáhnout Kali z internetu (doporučeno):**

```bash
# Nano verze (~300 MB download, ~950 MB po rozbalení)
bash install-kali --nano

# Nebo minimal verze (~větší, více nástrojů předinstalovaných)
bash install-kali --minimal

# Nebo full verze (~největší, kompletní sada nástrojů)
bash install-kali --full
```

**Varianta B — Máš už existující kali-arm64 rootfs v ~/:**

```bash
bash install-kali --local
```

Tohle přesune tvůj `~/kali-arm64` do proot-distro a vytvoří zpětný symlink.

### 5. Hotovo! Přihlas se do Kali

```bash
# Přes proot-distro (plná kontrola)
proot-distro login kali

# Nebo zkratkou
nh

# Jako root
nh-root
```

---

## Použití

| Příkaz | Popis |
|--------|-------|
| `proot-distro login kali` | Přihlášení do Kali (root) |
| `proot-distro login kali --user kali` | Přihlášení jako uživatel kali |
| `nh` | Rychlé přihlášení |
| `nh-root` | Rychlé přihlášení jako root |
| `nh apt update` | Spustit příkaz přímo |
| `proot-distro remove kali` | Odinstalovat Kali |
| `proot-distro backup kali` | Záloha celého rootfs |
| `proot-distro restore kali` | Obnovení ze zálohy |

---

## Uvnitř Kali — první kroky

Po prvním přihlášení doporučuju:

```bash
# Aktualizovat balíčky
apt update && apt upgrade -y

# Nainstalovat základní nástroje
apt install -y kali-tools-top10

# Nebo jen konkrétní nástroj
apt install -y nmap
```

---

## Odinstalace

```bash
# Přes installer
bash install-kali --remove

# Nebo ručně
proot-distro remove kali
rm -f $PREFIX/bin/nh $PREFIX/bin/nh-root
```

---

## Jak to funguje

```
Termux (Android)
 └── proot-distro
      └── kali (plugin kali.sh)
           └── Kali Linux rootfs
                ├── /usr/bin/  ← nástroje
                ├── /etc/      ← konfigurace
                └── ...        ← standardní Linux FS
```

Skript `install-kali` udělá tři věci:

1. **Vytvoří plugin** `kali.sh` v `/data/data/com.termux/files/usr/etc/proot-distro/`
   — říká proot-distro odkud stáhnout Kali rootfs
2. **Nainstaluje rootfs** buď stažením z Kali serverů, nebo přesunem lokálního
3. **Vytvoří zkratky** `nh` a `nh-root` pro rychlý přístup

---

## Známé omezení

- **Není to plný Linux** — běží přes proot (user-space emulace), ne skutečný chroot
- **Některé nástroje nemusí fungovat** — cokoliv co potřebuje raw sockety nebo kernel moduly (např. aircrack-ng pro Wi-Fi monitoring)
- **Výkon** — proot přidává overhead, ale pro většinu nástrojů je to v pohodě

---

## Licence

MIT
