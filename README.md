# Unshackle for Linux: releases

Signed packages of **Unshackle for Linux**, a porn blocker for Linux desktops that doesn't
get in the way of development work. It forces filtered DNS for every app, manages Chrome,
Brave and Firefox, and blocks every other browser, including Flatpak and Snap ones.
Loosening a protection waits for a cooldown; tightening applies at once. There is always a
way out: a cooldown Full Release, or a recovery code held by a trusted person.

This repository only hosts release files; see [Releases](../../releases). Each release has:

| File | What it is |
|---|---|
| `unshackle_X.Y.Z-1_amd64.deb` | Package for Debian, Ubuntu and derivatives |
| `unshackle-X.Y.Z-1.x86_64.rpm` | Package for Fedora, openSUSE and derivatives |
| `unshackle-X.Y.Z-1-x86_64.pkg.tar.zst` | Package for Arch and derivatives |
| `unshackle-X.Y.Z-x86_64.tar.gz` | The static binaries and units, used by the AUR package |
| `…arm64.deb`, `…aarch64.rpm`, `…aarch64.*` | The same for ARM machines (from 0.6.0) |
| `SHA256SUMS` | Checksums of the files above |
| `manifest.json` | Version, files and checksums, read by the updater |
| `PKGBUILD` | The AUR package's build file |
| `*.minisig` | A minisign signature for each file |

A pre-release's packages have `.rc.N` in their names, for example
`unshackle-0.6.0.rc.1-1.x86_64.rpm`.

## Verify before installing

Every release is signed with the same minisign key:

```
untrusted comment: minisign public key F3B6493C9DCF3CCA
RWTKPM+dPEm280Mpwu8HRJb/8sGrFmxGg+zn9B3s0LZ87TsJZn6vvu+Z
```

Check a download against it before installing, and don't install a package whose signature
doesn't verify, whoever sent it:

```bash
minisign -Vm <package> -P RWTKPM+dPEm280Mpwu8HRJb/8sGrFmxGg+zn9B3s0LZ87TsJZn6vvu+Z
```

Each release's notes repeat it, and installed copies pin it for updates.

Pre-releases (`-rc.N`) are for testing.

## Installing on Fedora

For Fedora Workstation or KDE (44, 45). Do the preparation first, while you're still an
admin: once Unshackle is set up, installing software goes through delays.

1. **Prepare.** Update (`sudo dnf upgrade --refresh`), then install the browsers you want
   **as rpm packages**: Unshackle manages Chrome, Brave and Firefox, and closes or removes
   every other browser, Flatpak and Snap ones included. Fedora's Firefox is already an rpm.

   ```bash
   sudo dnf install fedora-workstation-repositories minisign
   ```

   ```bash
   sudo dnf config-manager setopt google-chrome.enabled=1 && sudo dnf install google-chrome-stable
   ```

   ```bash
   sudo dnf config-manager addrepo --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo && sudo dnf install brave-browser
   ```

   Choose the trusted person who will hold your recovery code.

2. **Download** the rpm for your machine (`x86_64` or `aarch64`, as `uname -m` says) and its
   `.minisig` from a release's **Assets**, or with the GitHub CLI:

   ```bash
   gh release download v0.6.0-rc.1 --repo goldr0g3r/unshackle-linux-releases -p '*.x86_64.rpm*'
   ```

3. **Check it.** It must say `Signature and comment signature verified`:

   ```bash
   minisign -Vm unshackle-0.6.0.rc.1-1.x86_64.rpm -P RWTKPM+dPEm280Mpwu8HRJb/8sGrFmxGg+zn9B3s0LZ87TsJZn6vvu+Z
   ```

4. **Install.** This changes nothing yet; SELinux stays enforcing.

   ```bash
   sudo dnf install ./unshackle-0.6.0.rc.1-1.x86_64.rpm
   ```

5. **Turn protection on**, from your own account. It says what it will do and asks first.
   At the end it shows the **recovery code once**: give it to your trusted person. Then
   restart your browsers, and check that everything passes.

   ```bash
   sudo unshackle setup
   ```

   ```bash
   unshackle doctor
   ```

6. **Optional, last:** `sudo unshackle setup --sudo-gate` takes you out of `wheel`, so
   `sudo` can't undo the protection; admin work then goes through `unshackle admin`.

**Updates.** Stable releases install themselves (a daily check, or `sudo unshackle update`
now). Pre-releases never do: install each new `-rc` by hand as above (with the sudo gate on,
`unshackle admin install-file ./<file>.rpm`, which waits 15 minutes). `dnf upgrade` doesn't
update Unshackle; there's no dnf repository yet.

**Removing it** is refused once set up. Run `unshackle request full-release`, or
`unshackle-recover --full-release` with the recovery code; after 7 days,
`sudo dnf remove unshackle` works.

**Fedora Atomic** (Silverblue, Kinoite, Bazzite): `rpm-ostree install ./<file>.rpm`, reboot,
then continue from step 5. Updates are layered by hand the same way.
