# When `brew update` hangs forever
1. `brew untap homebrew/casks`
2. `brew update`
3. `brew update-reset`
4. `brew reinstall cask`
5. now verify the whole thing by repeating `brew update`

# Bumping for a new cask version
1. verify the serverside version of the cask with: `brew cask _stanza version {{cask_name}}`
2. compare the serverside version with the software website version
3. if indeed the server version is behind proceed to step 4
4. `brew bump-cask-pr --version <new_version> <outdated_cask>`
