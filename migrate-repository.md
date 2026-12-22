## Preparation

**Register Public Keys**
```sheel
curl -L -o ~/radova.asc https://raw.githubusercontent.com/radova-core/casteral/refs/heads/main/public/radova.asc
```
```sheel
sudo pacman-key --add ~/radova.asc
```

**Verify Public Keys**
```sheel
sudo pacman-key --lsign-key B8156841F6AA42A7
```


## Configuration

**Edit pacman config**

```shell
vim /etc/pacman.conf
```

**Register Ikaria repository**  

add config bellow before `[core]` at pacman.conf

```sheel
[ikaria]
SigLevel = Required DatabaseNever
Server = https://ikaria.radova.org/ikaria

[bamboo]
SigLevel = Required DatabaseOptional
Server = https://ikaria.radova.org/ikaria
Include = /etc/packer.d/bamboo

[string]
SigLevel = Required DatabaseOptional
Server = https://ikaria.radova.org/ikaria
Include = /etc/packer.d/string
```

**Replace Default mirror**  

Commenting [core] and [extra], see example bellow

```

#[core]
#Include = /etc/pacman.d/mirrorlist

#[extra-testing]
#Include = /etc/pacman.d/mirrorlist

#[extra]
#Include = /etc/pacman.d/mirrorlist
```

## register mirror

**register bamboo**
```
vim /etc/packer.d/bamboo
```
```
Server = https://geo.mirror.pkgbuild.com/core/os/$arch
Server = https://mirror.rackspace.com/archlinux/core/os/$arch
Server = https://archlinux.mailtunnel.eu/core/os/$arch
```

**register string**
```
vim /etc/packer.d/string
```
```
Server = https://geo.mirror.pkgbuild.com/extra/os/$arch
Server = https://mirror.rackspace.com/archlinux/extra/os/$arch
Server = https://archlinux.mailtunnel.eu/extra/os/$arch
```

## Verification

**Update Database**
```sheel
sudo pacman -Syy
```

**Check Available Package**
```sheel
sudo pacman -Sl ikaria
```

**Testing install ikaria package**

```sheel
sudo pacman -Syu aide
```

**Testing install upstream package**

```sheel
sudo pacman -Syu amberol
```
