## Contribution Guidelines

Please add packages in an alphabetic order. Please **highlight** the weak security spots that needs to be fixed.
If you update any information make sure to also change the date (MM/DD/YYYY) in the last entry. Only add **complete data sets** and only check the checkbox if the key/hash/ca/server **meets security standards described below**.

### Headline
* Software Name
* Link to upstream URL

### GPG
* Key Algorithm DSA/RSA1024/2048/4096
* [Full Fingerprint](https://lkml.org/lkml/2016/8/15/445)
* Multiple Keys can be listed
* Why we don't consider <1024bit (DSA/RSA) as valid GPG:
  * [Dealing with weakness in SHA-1](https://lwn.net/Articles/337745/)
  * [HOWTO prep for migration off of SHA-1 in OpenPGP](https://debian-administration.org/users/dkg/weblog/48)

### Hash
* NONE/MD5/SHA1/SHA256/SHA512
* Only SHA256 and SHA512 are considered secure

### HTTPS
* CA: Check the certificate in your browser
* Check the [Grade of the **download Server**](https://www.ssllabs.com/ssltest/)

### Server
* You can use [this website](http://www.toolsvoid.com/httpheaders) to inspect the server version.
* Only check the checkbox if the server is not known to be vulnerable:
  * [apache 2.4](https://httpd.apache.org/security/vulnerabilities_24.html)
  * [apache 2.2](https://httpd.apache.org/security/vulnerabilities_22.html)
  * [nginx](https://nginx.org/en/security_advisories.html)

You can use the template below to add new entries.

### [template]()
* [ ] GPG: DSA/RSA1024/2048/4096 [Full Fingerprint](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x) 
* [ ] Hash: NONE/MD5/SHA1/SHA256/SHA512
* [ ] HTTPS: CA [Grade X](https://www.ssllabs.com/ssltest/analyze.html?d=)
* [ ] Server Version:
* [Download URL]()
* Upstream Ticket
* Notes:
* Last checked: 

Here is a sample for the gpgit software:

### [gpgit](https://github.com/NicoHood/gpgit)
* [x] GPG: RSA4096 [97312D5EB9D7AE7D0BD4307351DAE9B7C1AE9161](https://pgp.mit.edu/pks/lookup?op=vindex&fingerprint=on&exact=on&search=0x97312D5EB9D7AE7D0BD4307351DAE9B7C1AE9161) 
* [x] Hash: SHA512
* [x] HTTPS: DigiCert Inc. [Grade A+](https://www.ssllabs.com/ssltest/analyze.html?d=github.com)
* [ ] Server Version: GitHub.com
* [Download URL](https://github.com/NicoHood/gpgit/releases)
* Upstream Ticket
* Notes:
* Last checked: 1/17/2017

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