# Random Pixel Studios – Linux repositories

Native package repositories for Debian, Ubuntu and Arch Linux. Install our apps once, and new versions
arrive with your normal system updates.

| App | apt / pacman package |
|---|---|
| [PixelCommander](https://github.com/RandomPixelStudios/PixelCommander) | `pixelcommander` |

### Ubuntu / Debian

*Ubuntu, Debian, Linux Mint, Pop!_OS and other apt-based distributions*

Add the Random Pixel Studios apt repository:

```sh
# Add the signing key
sudo curl -fsSLo /usr/share/keyrings/randompixelstudios.gpg https://randompixelstudios.github.io/repositoryservices/randompixelstudios.gpg

# Add the repository
echo "deb [signed-by=/usr/share/keyrings/randompixelstudios.gpg] https://randompixelstudios.github.io/repositoryservices/apt ./" | sudo tee /etc/apt/sources.list.d/randompixelstudios.list

# Install an app, e.g. PixelCommander
sudo apt update && sudo apt install pixelcommander
```

Updates arrive with your normal system updates:

```sh
sudo apt update && sudo apt upgrade
```

### Arch Linux

*Arch Linux, Manjaro, EndeavourOS, CachyOS and other pacman-based distributions*

Add the Random Pixel Studios pacman repository:

```sh
# Add and trust the signing key
curl -fsSL https://randompixelstudios.github.io/repositoryservices/randompixelstudios.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key A618CCE0569DE5E250336A9CC42B2AB93BFBAF64

# Add the repository to /etc/pacman.conf
printf '\n[randompixelstudios]\nServer = https://randompixelstudios.github.io/repositoryservices/arch\n' | sudo tee -a /etc/pacman.conf

# Install an app, e.g. PixelCommander
sudo pacman -Sy pixelcommander
```

Updates arrive with your normal system updates:

```sh
sudo pacman -Syu
```

<details>
<summary><b>Repository details &amp; removal</b></summary>
<br>

| | |
|---|---|
| Signing key fingerprint | `A618CCE0569DE5E250336A9CC42B2AB93BFBAF64` |
| apt repository | `https://randompixelstudios.github.io/repositoryservices/apt` |
| pacman repository | `https://randompixelstudios.github.io/repositoryservices/arch` |
| Public key | [randompixelstudios.asc](https://randompixelstudios.github.io/repositoryservices/randompixelstudios.asc) |

```sh
# Remove the apt repository
sudo rm /etc/apt/sources.list.d/randompixelstudios.list /usr/share/keyrings/randompixelstudios.gpg

# Remove the pacman repository: delete the [randompixelstudios] section from /etc/pacman.conf, then
sudo pacman-key --delete A618CCE0569DE5E250336A9CC42B2AB93BFBAF64
```

</details>

## For maintainers

- Add an app: one line `Owner/Repo` in [`apps.txt`](apps.txt). The `.deb` and `.pkg.tar.zst` files of its latest
  GitHub release are published.
- The workflow checks every hour for new releases and rebuilds the repositories only when something changed.
  Start it by hand under *Actions → Publish repositories* (option *force* rebuilds anyway).
- Signing key: repository secret `REPO_GPG_KEY`. Do not delete it: everybody who set up the repository trusts this key.
