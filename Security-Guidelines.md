### Packaging Checklist
* [Contact upstream](Template-for-contacting-upstreams) about missing security features
* Refuse to add new packages unless security standards are met
* Check the [package](Packages) entry for [correctness](https://github.com/NicoHood/gpgit/issues)
* Verify source with GPG signatures (.asc, .sig, .sign, gpg)
* Use [full fingerprints](https://lkml.org/lkml/2016/8/15/445) and full git hashes only
* Use sha512 hashes
* Include upstream hashes
* Use https downloads (also for git: git+https://)
* Use strong compressed packages (xz, lz) if available
* [Reproduceable builds](https://reproducible-builds.org/)
* Update the package information for [your distribution](home#distributions)

### General Recommendations
* Keep your unique, strong passwords secure
* Connect to IRC via TLS
* Sign/Encrypt your emails
* Encrypt your data
* Avoid online storage