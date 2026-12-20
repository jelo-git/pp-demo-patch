# Temat 18: Nakładki i łatki jako metoda rozszerzania — overlaye, br2-external, patch workflow, wersjonowanie. Demo: analiza gotowej łatki (diff) i jej efektu — interpretacja.

## Polecenia wywołane w demo

Pobranie buildroota:
```
git clone --branch 2025.05 https://gitlab.com/buildroot.org/buildroot.git
```

Przygotowanie drzewa br2-external:
```
mkdir -p br2-external/board/demo/rootfs_overlay/root
mkdir -p br2-external/board/demo/patches/ascii-invaders

cat << 'EOF' > br2-external/external.desc
name: DEMO_EXT
desc: br2-external z nakladka README i latka dla ASCII Invaders
EOF

cat << 'EOF' > br2-external/external.mk
include $(sort $(wildcard $(BR2_EXTERNAL_DEMO_EXT_PATH)/package/*/*.mk))
EOF

touch br2-external/Config.in

cat << 'EOF' > br2-external/board/demo/rootfs_overlay/root/README
DEMO FILE
Ten plik zostal dodany przez RootFS Overlay (BR2_ROOTFS_OVERLAY).
Uruchom gre poleceniem: ascii_invaders
EOF
```

Konfiguracja buildroota:
```
cd ~/buildroot

make BR2_EXTERNAL=~/br2-external qemu_arm_vexpress_defconfig

make menuconfig
```

1. Target packages -> Games -> ascii-invaders [Y]
2. Build options -> global patch and hash directories -> $(BR2_EXTERNAL_DEMO_EXT_PATH)/board/demo/patches
3. System configuration -> Root filesystem overlay directories -> $(BR2_EXTERNAL_DEMO_EXT_PATH)/board/demo/rootfs_overlay

(optional) Polecenie naprawiające PATH w WSL:
```
export PATH="$(echo "$PATH" | tr ':' '\n' | grep -v '^/mnt/c/' | paste -sd ':' -)"
```

Przygotowanie łatki:
```
make ascii-invaders-extract

cd output/build/ascii-invaders-1.0.1/

git init

git add .

git commit -m "base: original ascii-invaders source"

nano invaders.c
```

FIND: ``/ _` / __|/ __| | | | | '_ ``

```
    mvprintw(2, (COLS / 2) - 30, " ___      _      _      _                     _               ");
    mvprintw(3, (COLS / 2) - 30, "| _ \__ _| |_ __| |_   (_)_ ____   ____ _  __| | ___ _ __ ___ ");
    mvprintw(4, (COLS / 2) - 30, "|  _/ _` |  _/ _| ' \  | | '_ \\ \\ / / _` |/ _` |/ _ \\ '__/ __|");
    mvprintw(5, (COLS / 2) - 30, "|_| \__,_|\__\__|_||_| | | | | \\ V / (_| | (_| |  __/ |  \\__ \\");
    mvprintw(6, (COLS / 2) - 30, "                       |_|_| |_|\\_/ \\__,_|\\__,_|\\___|_|  |___/");

git commit -am "patch: change logo

Podmienia baner na ekranie startowym gry, aby zademonstrowac
automatyczne nakladanie latek z br2-external podczas budowania.

Upstream: N/A
Signed-off-by: Filip Batog <filip.batog@student.put.poznan.pl>"

git format-patch -1 -o ~/br2-external/board/demo/patches/ascii-invaders/

less /home/jelo/br2-external/board/demo/patches/ascii-invaders/0001-patch-change-logo.patch
```

Zbudowanie i nałożenie łatki:
```
cd ~/buildroot
make ascii-invaders-dirclean

make -j$(nproc)
```

Uruchomienie qemu (2 opcje):
```
cat board/qemu/arm-vexpress/readme.txt
./output/images/start-qemu.sh
```