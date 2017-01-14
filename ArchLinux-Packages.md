Please add packages in an alphabetic order into the correct repository ([core], [extra], [community], [multilib]). Please **highlight** the weak security spots that needs to be fixed.

## Contribution Guidelines

### OK/Status
* Valid options: OK|NO
* Okay determines that GPG and https are used and the hash is sha256 at a minimum. No other security issue occurs (Weak GPG key, short git hashes)
* Link to the PKGBUILD

### Package
* Exact name of the package in ArchLinux
* Name links to the entry in the [software sources list](Software-Sources-List#template)

### GPG
* Valid options: OK|NO|WEAK|AVAIL|MULTI
* MULTI is used when multiple keys are available
* OK|WEAK indicates the weakest security of multiple keys
* RSA 1024 keys are considered **WEAK**

### HASH
* Valid options: MD5|SHA1|SHA256|SHA384|SHA512|AVAIL
* Multiple hashes are possible, separated with a pipe "|"
* Available indicates that an upstream hash is available and not used.
* MD5 and SHA1 are considered to be **WEAK**
* Sha256 or better is considered to be secure (upstream or not)
* Upstream hashes should be prefixed with an "u" e.g. "uSHA512"

### HTTPS
* Valid options: OK|NO|WEAK|AVAIL|MULTI
* HTTPS refers to the source downloads
* Insecure upstream URLs should be added to Notes
* MULTI is used when multiple source servers are used
* OK|WEAK indicates the weakest security of multiple servers

### Reproducible
* Valid options: OK|NO|NA
* Tracks the current progress of the package being reproducible

### Notes
Notes may contain additional information such as:
* Link to bug reports (create if not existent)
* Short git hashes
* HTTPS upstream (not source) URL available
* Other security issues

Notes may **not** contain redundant information that can be found in the [software sources list](Software-Sources-List) such as:
* Information already tracked in the first columns
* HTTPS information
* Upstream hash available

## template
### [Repository]
| OK | Package | GPG | HASH | HTTPS | Reproducible | Notes |
|-----------------|-------------------------|-----|--------|-------|---------------|-------|
| [**NO**](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/template) | [template](Software-Sources-List#template) | **NO** | SHA256 | OK | NA | **Short git hash** |

## Archlinux Packages

### [core]
| OK | Package | GPG | HASH | HTTPS | Reproducible | Notes |
|-----------------|-------------------------|-----|--------|-------|---------------|-------|
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/acl) | [acl](Software-Sources-List#acl) | OK | SHA256 | OK | NA | HTTPS broken upstream, no hash upstream |
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/attr) | [attr](Software-Sources-List#attr) | OK | SHA256 | OK | NA | HTTPS broken upstream, no hash upstream |
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/autoconf) | [autoconf](Software-Sources-List#autoconf) | OK | **MD5** | **NO** | NA | [PKGBUILD doesn't use HTTPS for source-url](https://bugs.archlinux.org/task/52541) |
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/b43-fwcutter) | [b43-fwcutter](Software-Sources-List#b43-fwcutter) | **NO** | **MD5** | **NO** | NA | [PKGBUILD doesn't use GPG or HTTPS](https://bugs.archlinux.org/task/52539) |
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/bash) | [bash](Software-Sources-List#bash) | **WEAK** | **MD5** | OK | NA | [PKGBUILD doesn't use HTTPS for url](https://bugs.archlinux.org/task/52538) |
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/binutils) | [binutils](Software-Sources-List#binutils) | **NO** | **SKIP** | **NO** | NA | [PKGBUILD is pwned - "WONTFIX".](https://bugs.archlinux.org/task/49979) |
| [NO](https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/bison) | [bison](Software-Sources-List#bison) | **WEAK** | **MD5** | **NO** | NA |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

### [extra]

### [community]

### [multilib]