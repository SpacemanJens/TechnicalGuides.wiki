This is just some loose notes, so it is maybe not the best guide to follow

Link to the official documentation:
https://docs.github.com/en
https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github

My "private" notes:
To install gh we need to install the brew tool:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
And we need to add the brew tool to the PATH
```
echo >> /Users/jensvaldez/.zprofile && echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/jensvaldez/.zprofile && eval "$(/opt/homebrew/bin/brew shellenv)"
```
And then we can open a new terminal and install the gh tool
```
brew install gh
```
```
gh auth login
? Where do you use GitHub? GitHub.com
? What is your preferred protocol for Git operations on this host? SSH
? Generate a new SSH key to add to your GitHub account? Yes
? Enter a passphrase for your new SSH key (Optional): **************
? Title for your SSH key: spacemanSSHCLI
? How would you like to authenticate GitHub CLI? Login with a web browser
...
✓ Uploaded the SSH key to your GitHub account: /Users/UserX/.ssh/id_xxx.pub
✓ Logged in as SpacemanJens
```




