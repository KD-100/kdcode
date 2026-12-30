# KDCode

Downloads of KDCode for Mac. This repository holds the finished app, not its source.

KDCode needs a Mac with Apple silicon (M1 or newer).

## Install

In Terminal:

```
curl -fsSL https://github.com/KD-100/kdcode/releases/latest/download/install.sh | sh
```

Then open KDCode from Applications. The script checks the app's signature before it installs it.

You can also download the `.dmg` from [Releases](https://github.com/KD-100/kdcode/releases/latest) and drag KDCode to Applications. macOS then refuses to open it the first time, because KDCode is signed with its own certificate and Apple hasn't checked it. After that first try, go to System Settings > Privacy & Security and press **Open Anyway** next to KDCode. This is needed once, not for updates.

## Updates

KDCode looks for a new version when it starts and every six hours, and downloads it in the background. The button at the bottom of the sidebar then lights up. Press it to restart into the new version. Settings > General > About shows your version and has the same button.

An update that isn't signed with the same certificate as the first install is refused.

## The kd command

KDCode brings its command line tool with it. On every start the app copies `kd` to `~/.local/bin`, and if your terminal doesn't look there yet, it adds one line to your shell's start file (`~/.zshrc` for most people). Open a new terminal window and try `kd --help`.

## Extensions

These are separate and not part of the app. Add one in KDCode under Settings > Extensions > Add extension, with its link:

- [WhatsApp](https://github.com/KD-100/kd-whatsapp)
- [Slack](https://github.com/KD-100/kd-slack)
- [Gmail](https://github.com/KD-100/kd-gmail)
- [LinkedIn](https://github.com/KD-100/kd-linkedin)

They are unofficial: none is made or approved by the service it works with, and an account you use with them may be restricted. Read each one's README first.
