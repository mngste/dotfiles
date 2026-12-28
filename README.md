# dotfiles

Mes fichiers de configuration, gérés avec [chezmoi](https://www.chezmoi.io/).
Testés sur **Fedora** (Sway), **Arch Linux** (bureau niri + noctalia) et **Ubuntu** (bureau GNOME), préparés pour **Linux Mint 27** (bureau Cinnamon), utilisables aussi sur des serveurs **Debian/Ubuntu**.

Thème partout : **Tokyo Night** · police : **JetBrainsMono Nerd Font**.

## Installation

Sur une nouvelle machine, une seule commande : elle installe chezmoi, clone le dépôt et applique tout.

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply mngste
```

Depuis un clone existant du dépôt : `./install.sh`.

Au premier lancement, chezmoi demande si la machine est **headless** (sans écran) et **ephemeral** (VM, conteneur, machine jetable). Ces réponses décident de ce qui est installé (voir [Profils de machine](#profils-de-machine)).

### Au quotidien

```sh
chezmoi update        # récupère les changements du dépôt et les applique
chezmoi edit ~/.zshrc # modifie un fichier dans le dépôt
chezmoi diff          # ce qui changerait avant d'appliquer
chezmoi apply         # applique
chezmoi cd            # ouvre un shell dans le dépôt
```

`git.autoCommit` est activé : chaque `chezmoi edit`/`add` crée un commit local, à pousser ensuite.

## Contenu

| Outil | Rôle | Config |
|---|---|---|
| [kitty](https://sw.kovidgoyal.net/kitty/) | Terminal | `~/.config/kitty/` |
| [zsh](https://www.zsh.org/) + [starship](https://starship.rs/) | Shell et prompt | `~/.zshrc`, `~/.config/starship/` |
| [helix](https://helix-editor.com/) | Éditeur (par défaut) | `~/.config/helix/` |
| [yazi](https://yazi-rs.github.io/) | Gestionnaire de fichiers en terminal | `~/.config/yazi/` |
| [btop](https://github.com/aristocratos/btop), [fastfetch](https://github.com/fastfetch-cli/fastfetch) | Monitoring, infos système | `~/.config/btop/`, `~/.config/fastfetch/` |
| [nb](https://github.com/xwmx/nb) | Notes et favoris en ligne de commande | `~/.nbrc` |
| [niri](https://github.com/YaLTeR/niri) | Gestionnaire de fenêtres Wayland (défilement) | `~/.config/niri/` |
| [sway](https://swaywm.org/) | Gestionnaire de fenêtres Wayland (tiling), sur Fedora | `~/.config/sway/config.d/` |
| [noctalia](https://docs.noctalia.dev/) | Barre, notifications, fonds d'écran (lancé par niri) | — |
| fuzzel | Lanceur d'applications | `~/.config/fuzzel/` |
| waybar, mako | Barre (niri : `config.jsonc`, Sway : `sway.jsonc`) et notifications | `~/.config/waybar/`, `~/.config/mako/` |
| alacritty, ghostty | Anciens terminaux, configs gardées | `~/.config/alacritty/`, `~/.config/ghostty/` |

Fonds d'écran Tokyo Night dans [`assets/`](assets/). Sous Sway, `~/.local/share/backgrounds/wallpaper.jpg` est un lien vers l'un d'eux (à changer dans `dot_local/share/backgrounds/symlink_wallpaper.jpg.tmpl`).

### Shell (zsh)

`~/.bashrc` bascule automatiquement sur zsh s'il est installé.

- Plugins (téléchargés par chezmoi, voir `.chezmoiexternal.toml`) : autosuggestions, syntax-highlighting, history-substring-search, completions.
- Outils : zoxide, fzf + fd (aperçu avec bat), eza à la place de `ls`, bat à la place de `cat`.
- Alias principaux :

| Alias | Commande |
|---|---|
| `h`, `fh` | helix, helix sur un fichier choisi avec fzf |
| `update`, `install`, `remove`, `search` | dnf (Fedora), yay (Arch) ou apt (Debian/Ubuntu) |
| `y` | yazi (reste dans le dossier quitté) |
| `ll`, `la`, `tree` | eza |
| `g`, `gs`, `gc`, `gp`, `lg` | git, lazygit |
| `d`, `dps`, `dcu`, `dcd` | docker / docker compose |
| `k`, `kl`, `kn`, `kc` | kubectl, kubens, kubectx |
| `sc` / `ec` | recharger / éditer `.zshrc` |

- Raccourcis : `Ctrl+F` sélecteur de fichiers fzf, `↑`/`↓` recherche dans l'historique, `Ctrl+\` active/désactive les suggestions.

### Terminal (kitty)

| Raccourci | Action |
|---|---|
| `Ctrl+Shift+H/J/K/L` | Nouveau split à gauche / en bas / en haut / à droite |
| `Ctrl+Alt+H/J/K/L` | Aller au split voisin |
| `Ctrl+Shift+Z` | Split courant en plein écran (on/off) |
| `Ctrl+Shift+W` | Fermer le split |
| `Ctrl+Shift+T` / `Super+←/→` | Nouvel onglet / onglet précédent, suivant |
| `Super+Shift+T` | Renommer l'onglet |
| `Ctrl+Shift+R` | Recharger la config |

### SSH : la config suit sur les serveurs

Dans kitty, `ssh` est un alias de `kitten ssh`, qui envoie à chaque connexion :

- **sur tous les hôtes** : le terminfo de kitty (plus d'erreur `unknown terminal`) et l'intégration shell ;
- **sur le homelab** (`192.168.*`, voir `~/.config/kitty/ssh.conf`) : un prompt coloré (hôte en orange), les alias git/docker, `EDITOR` (hx, sinon nvim, sinon vi) et la config Helix. Ça marche avec **bash et zsh**.

Rien n’est écrasé sur le serveur : les fichiers vont dans `~/.config/kitty-remote/`, sauf `~/.bash_login` (qui charge d’abord le `~/.profile` du serveur, pour que ça marche aussi en root) et `~/.bash_aliases`. Le `~/.zshrc` du serveur reste chargé. Aucune installation n'est nécessaire côté serveur, sauf pour utiliser Helix.

#### Hôtes privés (hors GitHub)

Les noms et IP des machines ne sont pas dans le dépôt. Deux fichiers locaux, non versionnés, à créer sur chaque PC :

- `~/.ssh/config.d/homelab` : les blocs `Host` (le `~/.ssh/config` versionné fait `Include config.d/*`) ;
  ```
  Host nas
      HostName 192.168.1.20
      User root
  ```
- `~/.config/kitty/ssh-hosts.conf` : les mêmes noms, pour que kitten ssh y envoie la config (ignoré s'il n'existe pas) ;
  ```
  hostname nas proxmox1 docker
  include ssh-homelab.conf
  ```

### Éditeur

**Helix** (`hx`, éditeur par défaut) : LSP et Tree-sitter intégrés, aucune extension à gérer. Vérifier les langages avec `hx --health`, apprendre avec `hx --tutor`.

## Scripts d'installation

Lancés automatiquement par `chezmoi apply` (dans `.chezmoiscripts/`), seulement quand leur contenu change.

| Script | Fedora | Arch | Debian/Ubuntu/Mint |
|---|---|---|---|
| `000` paquets de base (git, fzf, fd, ripgrep, bat, btop, zoxide, zsh…) | ✅ dnf | ✅ pacman | ✅ apt |
| `000` bureau : Sway + Thunar et archives (Fedora), niri + waybar/fuzzel/mako (Arch), GNOME Tweaks + prérequis Citrix (Ubuntu), CopyQ + prérequis Citrix (Mint), gimp | sauf headless | sauf headless | sauf headless |
| `002` kitty + helix (+ LSP sur machine perso) | ✅ | ✅ | ✅ (kitty sauf headless) |
| `003` starship | ✅ | ✅ | Ubuntu, Mint |
| `004` yazi | ✅ | ✅ | Ubuntu, Mint (binaire GitHub) |
| `005` nb | perso | perso | perso |
| `006` yay (AUR) | | ✅ | |
| `007` curseurs Bibata | sauf headless | sauf headless | Ubuntu et Mint, sauf headless |
| `008` navigateur Helium | sauf headless | | |
| après : zsh comme shell par défaut | sauf ephemeral | sauf ephemeral | sauf ephemeral |
| `009` cliphist (dépôts Fedora, sinon COPR) | sauf headless | | |
| `010` navigateur Brave (dépôt officiel / AUR `brave-bin`) | sauf headless | sauf headless | Ubuntu et Mint, sauf headless |
| `014` Firefox en .deb (dépôt APT de Mozilla, à la place du Snap) + langue fr | | | Ubuntu, sauf headless |
| après : applis KDE du démarrage (Xwayland Video Bridge) réservées à Plasma | sauf headless | | |
| après : polices JetBrains Mono (Nerd Font) | perso, sauf headless | perso, sauf headless | Ubuntu et Mint : perso, sauf headless |
| après `011` : réglages GNOME (thème sombre, police, curseur, clavier, raccourcis, Night Light, extensions Clipboard Indicator et Tiling Shell) | | | Ubuntu, sauf headless |
| après `012` : portable : powertop, fwupd, thermald (Intel), démon de profils d'énergie, état de la batterie | portable | | Ubuntu et Mint, portable |
| après `013` : Timeshift, instantanés du système (5 quotidiens + 3 hebdo, `/home` exclu) | | | Ubuntu et Mint, sauf headless/ephemeral |
| après `015` : réglages Cinnamon (thème sombre, police, curseur, clavier, raccourcis, Night Light, captures, CopyQ) | | | Mint, sauf headless |

Sur les machines **headless**, ni kitty ni le bureau ne sont installés, et les configs de bureau (niri, sway, waybar, fuzzel, mako…) ne sont pas déposées.

## Profils de machine

Définis dans `.chezmoi.toml.tmpl`, utilisables dans les templates (`{{ .personal }}`…) :

| Variable | Signification | Détermination |
|---|---|---|
| `personal` | Machine perso (polices, nb, LSP…) | hostname reconnu, sinon question au premier lancement |
| `work` | Machine de travail | hostname reconnu |
| `headless` | Pas d'écran (pas de kitty, xclip…) | question au premier lancement |
| `ephemeral` | VM / conteneur (pas de `chsh`) | question, ou auto (Codespaces, conteneurs, utilisateurs `root`/`debian`/`ubuntu`/`vagrant`) |
| `osid` | `linux-fedora`, `linux-arch`, `linux-debian`, `linux-linuxmint`… | automatique |
| `laptop` | Portable (gestion d'énergie, commande `batterie`) | automatique : type de châssis DMI, sinon présence d'une batterie |

## Étapes manuelles

### Fedora

- Proton Pass CLI (alias `spc` / `spcl` pour l'agent SSH) :
  ```sh
  curl -fsSL https://proton.me/download/pass-cli/install.sh | bash
  ```
- [Proton Drive CLI](https://proton.me/support/drive-cli)

### Fedora : bureau Sway

Le script `000` installe Sway avec la config du spin Fedora (`@swaywm` + `sway-config-fedora`). Le dépôt ne contient que les **changements** par rapport à cette config, dans `~/.config/sway/config.d/` :

| Fichier | Contenu |
|---|---|
| `10-input.conf` | Clavier us/us-intl (`Super+Espace` pour changer), Caps Lock = Ctrl, touchpad |
| `20-outputs.conf` | Écrans, mêmes positions que niri |
| `30-look.conf` | Couleurs Tokyo Night, bordures, espaces entre fenêtres |
| `50-rules-perso.conf` | Firefox sur l'espace 1, kitty sur le 2, Thunar sur le 3, Brave sur le 4, virt-manager sur le 5 et la console des VM sur le 6 |
| `60-bindings-perso.conf` | Raccourcis repris de niri (ci-dessous) |
| `60-bindings-screenshot.conf` | Captures d'écran (remplace celui de Fedora) |
| `90-bar.conf` | Remplace la barre Fedora par waybar (`~/.config/waybar/sway.jsonc`) |
| `95-autostart-perso.conf` | udiskie (montage automatique des clés USB), cliphist (historique du presse-papiers) |

Un fichier qui porte le même nom qu'un fichier de `/usr/share/sway/config.d/` le remplace. **Ne pas créer `~/.config/sway/config`** : il désactiverait toute la config Fedora.

| Raccourci | Action |
|---|---|
| `Super+Entrée` | kitty |
| `Super+D` | fuzzel (applis) |
| `Super+B` | Firefox |
| `Super+Shift+B` | Brave |
| `Super+E` | Thunar (fichiers) |
| `Super+V` / `Super+Shift+V` | Historique du presse-papiers : recopier / effacer une entrée (`presse-papiers vider` pour tout effacer) |
| `Impr` / `Shift+Impr` / `Super+Impr` | Capture d'une zone / de l'écran / de la fenêtre (`~/Images/Captures` + presse-papiers) |
| `Super+Q` | Fermer la fenêtre |
| `Super+Tab` | Revenir à l'espace précédent |
| `Super+Shift+E` | Menu verrouiller / déconnexion / veille / redémarrer / éteindre (aussi le bouton ⏻ de la barre) |
| `Super+Alt+L` | Verrouiller |
| `Super+H/J/K/L`, `Super+Shift+H/J/K/L` | Focus / déplacer (raccourcis Sway par défaut) |
| `Super+Ctrl+←/→` | Passer sur l'écran de gauche / droite |
| `Super+Ctrl+Shift+←/→` | Envoyer la fenêtre sur l'écran de gauche / droite |
| `Super+Alt+Shift+←/→` | Envoyer l'espace de travail sur l'écran de gauche / droite |

Pour vérifier : `sway -C 2>&1 | grep -i error` (le code retour ne suffit pas). `swaymsg reload` recharge Sway, `pkill -SIGUSR2 waybar` recharge la barre. Les lignes `exec` (waybar, swayidle) ne sont relancées qu'à la reconnexion.

### Ubuntu : bureau GNOME (+ Citrix)

Installer **Ubuntu 26.04 LTS** (bureau GNOME par défaut), puis la commande d'installation habituelle. Le script `011` règle GNOME pour retrouver les habitudes de Sway :

| Raccourci | Action |
|---|---|
| `Super+Entrée` | kitty |
| `Super+D` | Liste des applis (taper pour chercher, comme fuzzel) |
| `Super+B` / `Super+Shift+B` | Navigateur par défaut / Brave |
| `Super+E` | Fichiers |
| `Super+V` | Historique du presse-papiers (extension Clipboard Indicator) |
| `Impr` / `Shift+Impr` / `Super+Impr` | Capture d'une zone (outil GNOME) / de l'écran / de la fenêtre (`Images/Captures d'écran` + presse-papiers) |
| `Super+Q` | Fermer la fenêtre |
| `Super+F` / `Super+Shift+F` | Agrandir ou restaurer la fenêtre / plein écran |
| `Super+1…9` / `Super+Shift+1…9` | Aller sur l'espace 1…9 / y envoyer la fenêtre (9 espaces fixes) |
| `Super+←/→/↑/↓` | Déplacer la fenêtre de tuile en tuile (extension Tiling Shell) |
| `Super+Ctrl+Shift+←/→/↑/↓` | Envoyer la fenêtre sur l'écran voisin (`Super+Shift+flèche` marche aussi) |
| `Super+Shift+E` | Fenêtre Redémarrer / Éteindre |
| `Super+Alt+L` (ou `Super+L`) | Verrouiller |
| `Super+M` | Notifications et agenda (GNOME le met aussi sur `Super+V`, repris pour le presse-papiers) |

Le dock d'Ubuntu lance ses applis avec `Super+1…9` : le script coupe ces raccourcis pour garder les espaces de travail.

Non repris de Sway : `Super+H/J/K/L` (focus / déplacement en tuiles ; sous GNOME `Super+H` réduit, `Super+L` verrouille), `Super+Tab` (GNOME : changer d'appli ; pas d'aller-retour entre deux espaces), passer le focus sur l'autre écran, envoyer un espace entier sur un autre écran (les espaces GNOME couvrent tous les écrans, l'écran secondaire reste fixe).

**Presse-papiers** : cliphist ne marche pas sous GNOME. Le script télécharge l'extension **Clipboard Indicator** sur extensions.gnome.org, l'active et la met sur `Super+V` ; elle apparaît **à la prochaine connexion**. Si le téléchargement échoue (pas de réseau, pas encore de version pour ce GNOME) : l'installer dans le **Gestionnaire d'extensions**, puis dans ses réglages mettre « Toggle the menu » sur `Super+V`.

**Tuiles** : le script installe et active de la même façon **Tiling Shell**, sans toucher à ses réglages (dispositions, marges… se changent depuis son icône dans la barre du haut). Une version déjà installée à la main est gardée avec ses réglages. **Tiling Assistant**, l'extension d'Ubuntu qui prend les mêmes raccourcis, est désactivée dès que Tiling Shell est en place ; pour y revenir, échanger les deux dans le **Gestionnaire d'extensions**.

Clavier us / us-intl, Caps Lock = Ctrl, thème sombre, curseur Bibata, fond d'écran Tokyo Night.

**Night Light** (écran plus chaud le soir) : activé de **20 h à 7 h**, à **4000 K**. Les valeurs se changent en haut du script `011`, puis `chezmoi apply` :

| Variable | Défaut | Rôle |
|---|---|---|
| `nuit_active` | `true` | `false` pour couper Night Light |
| `nuit_auto` | `false` | `true` pour suivre le coucher et le lever du soleil au lieu de l'horaire fixe |
| `nuit_debut` / `nuit_fin` | `20.0` / `7.0` | horaire fixe, en heures décimales (`21.5` = 21 h 30) |
| `nuit_temperature` | `4000` | en kelvins, de 1700 (très orangé) à 4700 (léger) ; GNOME propose 2700 par défaut |

Avec `nuit_auto=true`, GNOME a besoin de la position : le script active alors les **services de localisation** (Paramètres › Confidentialité › Localisation). Avec l'horaire fixe, il n'y touche pas.

Le script ne repasse que quand il change : un réglage fait à la main dans GNOME (Paramètres › Écrans › Éclairage nocturne) reste en place jusque-là. Pour voir la teinte tout de suite, en journée : Paramètres › Écrans › Éclairage nocturne, horaire de 0:00 à 23:59, puis remettre 20:00 à 7:00.

**Citrix Workspace** (supporté officiellement sur Ubuntu 26.04, redirection USB comprise) : les prérequis sont installés par le script `000`. Télécharger le `.deb` « Debian/Ubuntu » (x86_64) sur citrix.com, puis :

```sh
sudo apt install ./icaclient_*_amd64.deb
```

- USB : règles dans `/opt/Citrix/ICAClient/usb.conf` ; brancher le périphérique quand la fenêtre Citrix a le focus (ou `DesktopApplianceMode=True` dans `~/.ICAClient/wfclient.ini`). La redirection doit aussi être autorisée côté serveur.
- Erreur SSL au lancement : copier le certificat racine de l'entreprise dans `/opt/Citrix/ICAClient/keystore/cacerts/`, puis `sudo /opt/Citrix/ICAClient/util/ctx_rehash`.

### Ubuntu : Firefox (.deb de Mozilla au lieu du Snap)

Ubuntu fournit Firefox en Snap. Le script `014` le remplace par le paquet `.deb` du dépôt officiel de Mozilla, comme le recommande la [doc Mozilla](https://support.mozilla.org/kb/manually-install-firefox-linux). Le script en une ligne de Mozilla (`curl https://linux.firefox.com/ | sh`) fait la même chose mais pose des questions, donc chezmoi ne s'en sert pas. Le script `014` :

- pose la clé du dépôt dans `/etc/apt/keyrings/` (empreinte vérifiée) et le dépôt `/etc/apt/sources.list.d/mozilla.sources` ;
- donne la priorité 1000 au dépôt Mozilla et bloque le `firefox` d'Ubuntu (`/etc/apt/preferences.d/mozilla`), pour qu'apt ne remette jamais le Snap ;
- ajoute le dépôt aux mises à jour automatiques (`/etc/apt/apt.conf.d/51unattended-upgrades-firefox`) ;
- installe `firefox` et `firefox-l10n-fr` ;
- copie le profil du Snap dans `~/.config/mozilla/firefox`, là où Firefox range ses profils depuis la version 147 (seulement si Firefox est fermé et qu'aucun profil `.deb` n'existe encore, ni là ni dans l'ancien `~/.mozilla/firefox`) ;
- remplace Firefox Snap par Firefox .deb dans le dock et comme navigateur par défaut.

**À faire une fois à la main**, après avoir vérifié que Firefox (.deb) a bien repris marque-pages, mots de passe et extensions :

```sh
# Seulement si le script n'a pas copié le profil (Firefox était ouvert) : fermer Firefox, puis
# mettre de côté le profil vide éventuellement créé par Firefox .deb
[ -e ~/.config/mozilla/firefox ] && mv ~/.config/mozilla/firefox ~/.config/mozilla/firefox.vide
mkdir -p ~/.config/mozilla/firefox && cp -a ~/snap/firefox/common/.mozilla/firefox/. ~/.config/mozilla/firefox/
firefox -P                    # ou about:profiles : choisir l'ancien profil par défaut

sudo snap remove firefox      # snapd garde une copie des données : `snap saved`
```

### Ubuntu : instantanés du système (Timeshift)

Le script `013` installe **Timeshift** en mode rsync (système en ext4, le défaut d'Ubuntu) et le règle : **5 instantanés quotidiens + 3 hebdomadaires**, système seulement. Le dossier personnel n'est ni sauvegardé ni touché par une restauration : Timeshift sert à revenir en arrière après une mise à jour ou un réglage qui casse le système, **ce n'est pas une sauvegarde des données** (photos, documents : à sauvegarder à part). Les disques de VM (`/var/lib/libvirt/images`) sont exclus aussi.

Disque des instantanés, choisi sur la machine (aucun UUID dans le dépôt) :

1. une partition **étiquetée `timeshift`**, si elle existe ;
2. sinon le disque déjà choisi dans Timeshift ;
3. sinon la partition système.

La partition doit être en **ext4** (ou un autre système de fichiers Linux) : le mode rsync utilise des liens physiques, impossible en NTFS ou exFAT. Une première copie prend la taille du système (10 à 20 Go), les suivantes seulement ce qui a changé.

**M920q** : mettre les instantanés sur le HDD de données plutôt que sur le NVMe système, pour qu'ils survivent à une panne du SSD. Avant `chezmoi apply`, sur la partition ext4 du HDD (vérifier le nom avec `lsblk -f`) :

```sh
sudo e2label /dev/sda1 timeshift   # adapter /dev/sda1
```

Si le HDD doit aussi être lu depuis Windows, lui faire deux partitions : une NTFS pour les données partagées, une ext4 `timeshift` (30 à 50 Go suffisent).

Au quotidien :

- `sudo timeshift --create --comments "avant mise à jour"` : instantané à la main, avant une grosse mise à jour ;
- `sudo timeshift --list` : liste ; `sudo timeshift-gtk` : interface (changer de disque, restaurer) ;
- `sudo timeshift --restore` : restauration (depuis le système, ou depuis une clé live Ubuntu si le système ne démarre plus).

Les quotidiens/hebdos se règlent en haut du script (`quotidiens`, `hebdos`). Le script ne s'occupe ni de Fedora ni d'Arch : Fedora est en btrfs avec une disposition de sous-volumes que Timeshift ne gère pas ; l'équivalent y est **snapper** (+ `btrfs-assistant` pour l'interface). Sur un Ubuntu installé en btrfs avec les sous-volumes `@`/`@home`, le script passe Timeshift en mode btrfs (instantanés sur le disque système).

### Linux Mint : bureau Cinnamon (+ Citrix)

Pour **Linux Mint 27** (base Ubuntu 26.04), édition **Cinnamon**, session par défaut (X11 : ne pas choisir « Cinnamon on Wayland », que Citrix ne supporte pas officiellement).

**Avant d'installer en dual boot** : l'installeur de Mint 27 n'a plus l'option « installer à côté de Windows », le partitionnement se fait à la main. Sauvegarder d'abord, garder la partition Windows et la partition EFI existante (à monter sur `/boot/efi` **sans la formater**), et n'installer que dans l'espace libre ou à la place de l'ancien Linux.

Puis, dans la session Cinnamon (pas en SSH ni en console : les réglages ont besoin du bureau) :

```sh
sudo apt install curl git
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply mngste
```

Mint bloque les Snaps : ne pas installer chezmoi avec `snap` comme sur Ubuntu. À la fin, se déconnecter puis se reconnecter. Le script `015` règle Cinnamon comme le `011` règle GNOME :

| Raccourci | Action |
|---|---|
| `Super+Entrée` | kitty |
| `Super+D` (ou `Super` seul) | Menu des applis (taper pour chercher) |
| `Super+B` / `Super+Shift+B` | Navigateur par défaut / Brave |
| `Super+E` | Fichiers (Nemo) |
| `Super+V` | Historique du presse-papiers (CopyQ) |
| `Impr` / `Shift+Impr` / `Super+Impr` | Capture d'une zone / de l'écran / de la fenêtre (`Images/Captures` + presse-papiers) |
| `Super+Q` (ou `Alt+F4`) | Fermer la fenêtre |
| `Super+F` / `Super+Shift+F` | Agrandir ou restaurer la fenêtre / plein écran |
| `Super+1…9` / `Super+Shift+1…9` | Aller sur l'espace 1…9 / y envoyer la fenêtre |
| `Super+←/→/↑/↓` | Ranger la fenêtre par moitiés et quarts d'écran (tuiles de Cinnamon) |
| `Super+Ctrl+Shift+←/→/↑/↓` | Envoyer la fenêtre sur l'écran voisin (`Super+Shift+flèche` marche aussi) |
| `Super+Shift+E` | Fenêtre Redémarrer / Éteindre |
| `Super+Alt+L` (ou `Super+L`) | Verrouiller |
| `Super+Espace` | Clavier us / us-intl |

Différences avec Ubuntu :

- **Tuiles** : Tiling Shell n'existe que pour GNOME. Pour des dispositions en grille, l'extension **gTile** s'installe depuis Paramètres système › Extensions (non installée par le script).
- **Firefox** : Mint le fournit déjà en `.deb`, le script `014` ne s'applique donc pas.
- **Night Light** : mêmes valeurs (20 h à 7 h, 4000 K), en haut du script `015`. `nuit_mode` vaut `manual` (horaire fixe), `auto` (coucher et lever du soleil, d'après le fuseau horaire) ou `always`.
- **Timeshift** : déjà fourni par Mint, le script `013` pose les mêmes réglages que sur Ubuntu.
- **LMDE** (Mint sur base Debian) a le même identifiant mais n'est pas prévu ici.

**Citrix Workspace** : Mint n'est pas dans la liste des systèmes supportés par Citrix, mais sa base Ubuntu 26.04 y est (à partir de la version 2608). Les prérequis sont installés par le script `000` ; ensuite, même `.deb` et mêmes réglages que dans la section Ubuntu ci-dessus.

### Portable (ThinkPad T14) : batterie

Le script `012` garde le démon de profils d'énergie de la distro (**power-profiles-daemon** sur Ubuntu et Mint, **tuned-ppd** sur Fedora) : c'est lui que pilote le menu batterie de GNOME ou de Cinnamon. **Ne pas installer TLP** en plus, les deux se battent pour les mêmes réglages.

- `batterie` : usure (capacité actuelle / d'origine), cycles, seuils de charge, consommation en watts, profil actif.
- `powerprofilesctl set power-saver` (ou menu batterie de GNOME) : mode économie. GNOME y passe tout seul quand la batterie est faible.
- `sudo powertop` : ce qui consomme, onglet « Tunables » pour les réglages manquants (ne pas lancer `--auto-tune` au démarrage : il met souris et claviers USB en veille).
- Firmware : `fwupdmgr get-updates` puis `fwupdmgr update` (BIOS, contrôleur de batterie, SSD, Thunderbolt via LVFS). Brancher le secteur avant.
- Seuils de charge (garder la batterie entre 75 et 80 % quand le portable reste branché) : GNOME, Paramètres › Énergie › « Préserver la santé de la batterie ».

### Arch : bureau niri + noctalia

```sh
sudo pacman -S niri
yay -S noctalia-git          # yay s'installe via le script 006, sans sudo
```

Réglages du compositeur pour noctalia : [doc niri](https://docs.noctalia.dev/v5/getting-started/compositor-settings/niri/).

#### Pywalfox (couleurs de Firefox synchronisées avec noctalia)

```sh
pipx install pywalfox
```

1. Installer l'[extension Firefox Pywalfox](https://addons.mozilla.org/fr/firefox/addon/pywalfox/).
2. Dans noctalia : **Settings → Color Scheme → Templates → Programs**, activer **Firefox (Pywalfox)**.
