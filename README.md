# CanonVault Games

Landing page for CanonVault's browser games: https://canonvault.github.io/games/

Each game is its own public repo with GitHub Pages on `main`:

| Game | Repo | Live |
|---|---|---|
| We Few | CanonVault/we-few | https://canonvault.github.io/we-few/ |
| Sealed Orders | CanonVault/sealed-orders | https://canonvault.github.io/sealed-orders/ |
| Nine Grounds | CanonVault/nine-grounds | https://canonvault.github.io/nine-grounds/ |

To add a game, add an entry to `GAMES` in `index.html` and a 5:3 image in `img/`.

## Git account

These repos push as **CanonVault** through the GitHub CLI, not the default
keychain login. Each repo's local git config pins that:

    git config credential.helper ''
    git config --add credential.helper '!f(){ echo username=CanonVault; echo "password=$(gh auth token --user CanonVault)"; }; f'
