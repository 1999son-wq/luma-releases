# LUMA Releases

Download catalog for **LUMA Manager**, the installer and updater for LUMA plug-ins for Adobe After Effects.

- `catalog.json`: the list of available plug-ins, versions and download links.
- `catalog.json.sig`: the Ed25519 signature of `catalog.json`. LUMA Manager refuses a catalog that is not signed with the publisher's key.
- [Releases](https://github.com/1999son-wq/luma-releases/releases): plug-in packages (ZIP) and LUMA Manager installers.
- [INSTALL.md](INSTALL.md): how to install LUMA Manager (한국어 / English / 日本語).

Install plug-ins with LUMA Manager rather than downloading the ZIP files directly. The manager checks each file's SHA-256 against the signed catalog before it installs anything.

---

**LUMA Releases**: LUMA Manager가 읽는 다운로드 목록입니다. 플러그인은 LUMA Manager로 설치하세요. 매니저는 각 파일을 서명된 목록과 대조한 뒤에 설치합니다.

<!-- Publishing: see README.md in the private luma-manager repository ("플러그인 새 버전 올리기"). -->
