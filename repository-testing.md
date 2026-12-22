**Edit pacman config**

```shell
vim /etc/pacman.conf
```
Add this repository before `[core]`

```sheel
[ikaria]
SigLevel = Required DatabaseNever
Server = https://ikaria.radova.org/ikaria
```

**Register Radova GPG Public Keys**
```sheel
curl -L -o ~/radova.asc https://raw.githubusercontent.com/radova-core/casteral/refs/heads/main/public/radova.asc
```
```sheel
sudo pacman-key --add ~/radova.asc
```

**Verification Keys**
```sheel
sudo pacman-key --lsign-key B8156841F6AA42A7
```

**Update Database**
```sheel
sudo pacman -Syy
```

**Check Available Package**
```sheel
sudo pacman -Sl ikaria
```

**testing install package**

```sheel
sudo pacman -Syu aide
```
