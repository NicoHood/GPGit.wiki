Please add packages in an alphabetic order. If you update any information make sure to also change the date (MM/DD/YYYY) in the last entry. Only add **complete data sets** and only check the checkbox if the key/hash/ca/server **meets security standards (>2048bit/>sha256)**.

You can use [this website](http://www.toolsvoid.com/httpheaders) to inspect the server version, then check if a server is vulnerable. Only check the checkbox if the server is not known to be vulnerable:
* [apache 2.4](https://httpd.apache.org/security/vulnerabilities_24.html)
* [apache 2.2](https://httpd.apache.org/security/vulnerabilities_22.html)
* [nginx](https://nginx.org/en/security_advisories.html)

Why we don't consider <1024bit (DSA) as valid GPG:
* [Dealing with weakness in SHA-1](https://lwn.net/Articles/337745/)
* [HOWTO prep for migration off of SHA-1 in OpenPGP](https://debian-administration.org/users/dkg/weblog/48)



You can use the template below to add new entries.

### [template]()
* [ ] GPG: [](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x) 
* [ ] Hash:
* [ ] HTTPS: [Grade X](https://www.ssllabs.com/ssltest/analyze.html?d=)
* [ ] Server Version:
* [Download URL]()
* Upstream Ticket
* Notes:
* Last checked: 

---

# Index
* [A](#a)
* [B](#b)

## A

### [acl](https://savannah.nongnu.org/projects/acl)
* [x] GPG: [600CD204FBCEA418BD2CA74F154343260542DF34](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x600CD204FBCEA418BD2CA74F154343260542DF34) 
* [ ] Hash:
* [ ] HTTPS: Gandi [Grade C](https://www.ssllabs.com/ssltest/analyze.html?d=savannah.nongnu.org)
* [ ] Server Version: Apache/2.2.16 (Debian)
* [Download URL](https://download.savannah.gnu.org/releases/acl/)
* Upstream Ticket
* Notes: download.savannah.gnu.org redirects to HTTP and outdated servers! [See Savannah bug #109219.](https://savannah.gnu.org/support/?109219)
* Last checked: 1/13/17

### [attr](https://savannah.nongnu.org/projects/attr)
* [x] GPG: [600CD204FBCEA418BD2CA74F154343260542DF34](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x600CD204FBCEA418BD2CA74F154343260542DF34) 
* [ ] Hash:
* [ ] HTTPS: Gandi [Grade C](https://www.ssllabs.com/ssltest/analyze.html?d=savannah.nongnu.org)
* [ ] Server Version: Apache/2.2.16 (Debian)
* [Download URL](https://download.savannah.gnu.org/releases/attr/)
* Upstream Ticket
* Notes: download.savannah.gnu.org redirects to HTTP and outdated servers! [See Savannah bug #109219.](https://savannah.gnu.org/support/?109219)
* Last checked: 1/13/17

### [autoconf](https://www.gnu.org/software/autoconf/autoconf.html)
* [x] GPG: [71C2CC22B1C4602927D2F3AAA7A16B4A2527436A](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x71C2CC22B1C4602927D2F3AAA7A16B4A2527436A) 
* [ ] Hash:
* [x] HTTPS: Let's Encrypt [Grade A](https://www.ssllabs.com/ssltest/analyze.html?d=ftp.gnu.org&latest)
* [ ] Server Version: Apache/2.4.7 (Trisquel_GNU/Linux)
* [Download URL](https://ftp.gnu.org/gnu/autoconf/)
* Upstream Ticket
* Notes:
* Last checked: 1/13/17

## B

### [b43-fwcutter](http://wireless.kernel.org/en/users/Drivers/b43)
* [x] GPG: [757FAB7CED1814AE15B4836E5FB027474203454C](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x757FAB7CED1814AE15B4836E5FB027474203454C) 
* [ ] Hash:
* [x] HTTPS: Let's Encrypt [Grade B](https://www.ssllabs.com/ssltest/analyze.html?d=bues.ch&latest)
* [ ] Server Version: Apache/2.4.10
* [Download URL](https://bues.ch/b43/fwcutter/)
* Upstream Ticket
* Notes:
* Last checked: 1/13/17

### [bash](https://www.gnu.org/software/bash)
* [ ] GPG: [7C0135FB088AAF6C66C650B9BB5869F064EA74AB](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x7C0135FB088AAF6C66C650B9BB5869F064EA74AB) **WEAK**
* [ ] Hash:
* [x] HTTPS: Let's Encrypt [Grade A](https://www.ssllabs.com/ssltest/analyze.html?d=ftp.gnu.org&latest)
* [ ] Server Version: Apache/2.4.7 (Trisquel_GNU/Linux)
* [Download URL](https://ftp.gnu.org/gnu/bash/)
* Upstream Ticket
* Notes:
* Last checked: 1/13/17

### [binutils](https://www.gnu.org/software/binutils)
* [ ] GPG: [EAF1C276A747E9ED86210CBAC3126D3B4AE55E93](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0xEAF1C276A747E9ED86210CBAC3126D3B4AE55E93) **WEAK**
* [ ] Hash:
* [x] HTTPS: Let's Encrypt [Grade A](https://www.ssllabs.com/ssltest/analyze.html?d=ftp.gnu.org&latest)
* [ ] Server Version: Apache/2.4.7 (Trisquel_GNU/Linux)
* [Download URL](https://ftp.gnu.org/gnu/binutils/)
* Upstream Ticket
* Notes:
* Last checked: 1/13/17

### [bison](https://www.gnu.org/software/bison)
* [ ] GPG: [7DF84374B1EE1F9764BBE25D0DDCAA3278D5264E](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x7DF84374B1EE1F9764BBE25D0DDCAA3278D5264E) **WEAK**
* [ ] Hash:
* [x] HTTPS: Let's Encrypt [Grade A](https://www.ssllabs.com/ssltest/analyze.html?d=ftp.gnu.org&latest)
* [ ] Server Version: Apache/2.4.7 (Trisquel_GNU/Linux)
* [Download URL](https://ftp.gnu.org/gnu/binutils/)
* Upstream Ticket
* Notes:
* Last checked: 1/13/17

### [bridge-utils](https://www.linuxfoundation.org/collaborate/workgroups/networking/bridge)
* [x] GPG: [9F6FC345B05BE7E766B83C8F80A77F6095CDE47E](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x9F6FC345B05BE7E766B83C8F80A77F6095CDE47E) 
* [x] Hash: SHA256
* [x] HTTPS: Gandi [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=kernel.org)
* [ ] Server Version: nginx
* [Download URL](https://www.kernel.org/pub/linux/utils/net/bridge-utils/)
* Upstream Ticket
* Notes:
* Last checked: 1/14/17

### [btrfs-progs](https://btrfs.wiki.kernel.org/)
* [x] GPG: [F2B41200C54EFB30380C1756C565D5F9D76D583B](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0xF2B41200C54EFB30380C1756C565D5F9D76D583B) 
* [x] Hash: SHA256
* [x] HTTPS: Gandi [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=kernel.org)
* [ ] Server Version: nginx
* [Download URL](https://www.kernel.org/pub/linux/kernel/people/kdave/btrfs-progs/)
* Upstream Ticket
* Notes:
* Last checked: 1/14/17

### [bzip2](http://www.bzip.org)
* [ ] GPG:
* [ ] Hash: MD5
* [ ] HTTPS:
* [ ] Server Version: Apache/2.2.15 (CentOS)
* [Download URL](http://www.bzip.org/downloads.html)
* Upstream Ticket: Email to julian@bzip.org (NicoHood)
* Notes:
* Last checked: 1/14/17

## C

### [cmake](https://cmake.org/)
* [ ] GPG:
* [x] Hash: SHA256
* [x] HTTPS: DigiCert Inc. [Grade A](https://www.ssllabs.com/ssltest/analyze.html?d=cmake.org)
* [ ] Server Version: Apache
* [Download URL](https://cmake.org/files/)
* Upstream Ticket
* Notes:
* Last checked: 1/14/17

### [cracklib](https://github.com/cracklib/cracklib/)
* [ ] GPG:
* [ ] Hash:
* [x] HTTPS: DigiCert Inc. [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=github.com)
* [ ] Server Version: GitHub.com
* [Download URL](https://github.com/cracklib/cracklib/releases)
* [Upstream Ticket](https://github.com/cracklib/cracklib/issues/11)
* Notes:
* Last checked: 1/14/17

### [crda](https://wireless.kernel.org/en/developers/Regulatory/CRDA)
* [x] GPG: [E4053F8D0E7C4B9A0A20AB27DC553250F8FE7407](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0xE4053F8D0E7C4B9A0A20AB27DC553250F8FE7407)
* [x] Hash: SHA256
* [x] HTTPS: Gandi [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=kernel.org)
* [ ] Server Version: nginx
* [Download URL](https://kernel.org/pub/software/network/crda/)
* Upstream Ticket
* Notes:
* Last checked: 1/14/17

### [cronie](https://fedorahosted.org/cronie/)
* [ ] GPG:
* [ ] Hash:
* [x] HTTPS: DigiCert Inc [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=fedorahosted.org)
* [ ] Server Version: Apache/2.2.15 (Red Hat)
* [Download URL](https://fedorahosted.org/releases/c/r/cronie/)
* [Upstream Ticket](https://fedorahosted.org/cronie/ticket/24)
* Notes:
* Last checked: 1/14/17

### [cryptsetup](https://www.kernel.org/pub/linux/utils/cryptsetup/)
* [x] GPG: [2A2918243FDE46648D0686F9D9B0577BD93E98FC](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x2A2918243FDE46648D0686F9D9B0577BD93E98FC)
* [x] Hash: SHA256
* [x] HTTPS: Gandi [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=kernel.org)
* [ ] Server Version: nginx
* [Download URL](https://www.kernel.org/pub/linux/utils/cryptsetup/)
* Upstream Ticket
* Notes:
* Last checked: 1/14/17

### [curl](https://curl.haxx.se)
* [x] GPG: [27EDEAF22F3ABCEB50DB9A125CC908FDB71E12C2](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x27EDEAF22F3ABCEB50DB9A125CC908FDB71E12C2)
* [ ] Hash:
* [x] HTTPS: Let's Encrypt [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=curl.haxx.se)
* [ ] Server Version: Apache
* [Download URL](https://curl.haxx.se/download/)
* Upstream Ticket
* Notes:
* Last checked: 1/14/17


---

## TODO

### Upstreams that started using GPG:
* [arc-gtk theme](https://github.com/horst3180/arc-theme/issues/695#issuecomment-261723347)
* [arc-icon theme](https://github.com/horst3180/arc-icon-theme/issues/35)
* [create_ap](https://github.com/oblique/create_ap/issues/214)
* [qtox](https://github.com/qTox/qTox/issues/3912)
* [utox](https://github.com/uTox/uTox/issues/502)
* [toxic](https://github.com/JFreegman/toxic/issues/417)
* [toxcore](https://github.com/irungentoo/toxcore/issues/1624)
* [snap-pac](https://github.com/wesbarnett/snap-pac/issues/9)
* [snap-sync](https://github.com/wesbarnett/snap-sync/issues/18)
* [duc](https://github.com/zevv/duc/issues/155)
* [libsodium](https://github.com/jedisct1/libsodium/issues/446)
* [libfilteraudio](https://github.com/irungentoo/filter_audio/issues/37)
* [tuntox](https://github.com/gjedeer/tuntox/issues/29)
* [ipod-shuffle-4g](https://github.com/nims11/IPod-Shuffle-4g/issues/39)

### Upstreams that refuse/postponed to use GPG:
* [atom](https://github.com/atom/atom/issues/13301)
* [mooltipass](https://github.com/limpkin/mooltipass/issues/289)
* [whipper](https://github.com/JoeLametta/whipper/issues/77)
* xfce -> irc, mail to xfce@xfce.org

### Upstreams that do not use GPG yet:
* [arduino](https://github.com/arduino/Arduino/issues/5619)
* [hyperion](https://github.com/hyperion-project/hyperion/issues/730)
* [snapper](https://github.com/openSUSE/snapper/issues/295)
* [antox](https://github.com/Antox/Antox/issues/368)
* [moolticute](https://github.com/raoulh/moolticute/issues/11)
* [fontbuilder](https://github.com/andryblack/fontbuilder/issues/26)
* [pypng](https://github.com/drj11/pypng/issues/74)
* [libarchive](https://github.com/libarchive/libarchive/issues/847)
* QT -> email to feedback@qt.io
* [compton](https://github.com/chjj/compton/issues/401)
* [icu](https://ssl.icu-project.org/trac/ticket/12871)
* https://bugs.erlang.org/browse/ERL-291
