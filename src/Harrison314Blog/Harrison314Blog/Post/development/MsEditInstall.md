Published: 29.11.2026
Title: Inštalácia Edit
Menu: Inštalácia MS Edit na Linuxe
Cathegory: Dev
Description: Krátky návod, ako nainštalovať MS Edit na Linux.
---

Nasledujúcim príkazom nainštalujete MS Edit na Debian based Linux priamo z githabu,  ale je premenovaný na `msedit` aby nedošlo ku kolízii mien.

```
curl -L https://github.com/microsoft/edit/releases/download/v2.0.0/edit-2.0.0-x86_64-linux-gnu.tar.gz | tar -xzO edit > /tmp/edit && sudo install -m 755 /tmp/edit /usr/local/bin/msedit && rm /tmp/edit

```
