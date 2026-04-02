# gost3411-2012 RPM package

This repository contains the RPM package files for
[streebog](https://github.com/adegtyarev/streebog) - a GOST R 34.11-2012
(RFC 6986, Streebog) cryptographic hash function developed by Alexey Degtyarev.

## Installation

RPM packages are built in [OBS](https://build.opensuse.org/) and available for
installation:

* AlmaLinux OS 9 and other EL 9 derivatives:
  ```shell
  $ sudo dnf config-manager --add-repo https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/9/AlmaLinux_9/home:R3XDW:desktop:EL:9.repo

  $ sudo rpm --import https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/9/AlmaLinux_9/repodata/repomd.xml.key

  $ sudo dnf install gost3411-2012
  ```

* AlmaLinux OS 10 and other EL 10 derivatives:
  ```shell
  $ sudo dnf config-manager --add-repo https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/10/AlmaLinux_10/home:R3XDW:desktop:EL:10.repo

  $ sudo rpm --import https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/EL:/10/AlmaLinux_10/repodata/repomd.xml.key

  $ sudo dnf install gost3411-2012
  ```

* openSUSE Leap 16.0:
  ```shell
  $ sudo zypper addrepo https://download.opensuse.org/repositories/home:/R3XDW:/desktop:/Leap:/16.0/openSUSE_Leap_16.0/home:R3XDW:desktop:Leap:16.0.repo

  $ sudo zypper install gost3411-2012
  ```

## Licensing

* The `streebog` upstream project is licensed under
  [BSD 2-Clause](https://github.com/adegtyarev/streebog/blob/master/LICENSE) OR
  [GNU General Public License v2.0 or later](https://github.com/adegtyarev/streebog/blob/master/LICENSE.GPL2) at your option.
* The RPM package files in this repository are licensed under
  [MIT](LICENSE).
