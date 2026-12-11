![GitHub Release](https://img.shields.io/github/v/release/ajrosen/bitwarden-accelerator?logo=bitwarden)
![GitHub Downloads (specific asset, latest release)](https://img.shields.io/github/downloads/ajrosen/bitwarden-accelerator/latest/Bitwarden.Accelerator.alfredworkflow?displayAssetName=false&label=downloads)
![GitHub Downloads (specific asset, all releases)](https://img.shields.io/github/downloads/ajrosen/bitwarden-accelerator/Bitwarden.Accelerator.alfredworkflow?label=total%20downloads&displayAssetName=false)

# Bitwarden Accelerator

Interact with [Bitwarden CLI](https://bitwarden.com/help/cli/).

---

## Table of Contents

* [Key Features](#key-features)
* [Installing](#installing)
* [Options](#options)
* [Invoking](#invoking)
* [Main Menu](#main-menu)
  * [Unauthenticated](#unauthenticated)
  * [Vault is locked](#vault-is-locked)
  * [Vault is unlocked](#vault-is-unlocked)
* [Item List](#item-list)
* [More Menu](#more-menu)
* [Edit Item Menu](#edit-item-menu)
* [Managing favorites icons](#managing-favorites-icons)
* [Reporting Bugs](#bugs)

---

## Key Features

#### Logging in

* Login with username and password, or API Key
* Two-step logins with Authenticator app, YubiKey OTP, or Email
* Unlock your vault with Touch ID
* Activity timeout to logout or lock your vault

#### Selecting items

* Recently selected item is listed first
* Automatically searches for the active browser tab's domain name
* Favorite items are indicated with a ❤️
* Search different fields of an item
	* Any item by its name or folder
	* Logins by username or URL
	* Cards by brand (eg., search for "Visa")
	* Identities by any field in the item


#### Adding items

* Add new login items to your vault

#### Selecting fields

* Copy username, password, TOTP code, or notes to the clipboard
* Copy TOTP code instead of password if called shortly after copying an item's password

#### Editig fields

* Edit or remove an item's name, username, password, TOTP or URIs without leaving Alfred

#### Miscellaneous

* Download an item's attachments
* Search your archive, archive and unarchive items
* Limit searches to a single vault and/or collection to prevent shoulder-surfing
* View any item in a separate window to copy/paste multiple fields easily
* View any item's fields within Alfred when using a [Universal Action](https://www.alfredapp.com/universal-actions/)
* (Optional) Automatically sync vault in the background using a macOS Launch Agent
* (Optional) Display each item's favorites icon

---

## Installing

1. Download the workflow <a href="https://github.com/ajrosen/Bitwarden-Accelerator/releases/latest/download/Bitwarden.Accelerator.alfredworkflow">here</a>
2. Open the downloaded file to add it to Alfred
3. Install the *Bitwarden CLI*<sup>(1)</sup> from the [Bitwarden website](https://bitwarden.com/help/cli/), with `brew install bitwarden-cli`, or with `port -N install bitwarden-cli`.
4. Install *jq*<sup>(2)</sup> from from the [website](https://jqlang.github.io/jq/download/), with `brew install jq`, or with `port -N install jq`.

Or install as a [Homebrew](https://brew.sh) formula:

```
brew tap ajrosen/tap
brew install bitwarden-accelerator
```

This method ensures the Bitwarden CLI and jq dependencies are met.  However, *uninstalling* the Homebrew formula will **not** uninstall the Bitwarden Accelerator workflow.

---

## Options

### Bitwarden user

Your Bitwarden email address.

### Auto Sync

Installs a macOS *Launch Agent* that automatically syncs your vault every *Sync Interval* minutes.

### Login method

Choose whether to be prompted for your *Password* or use an *API Key* to login.  *SSO* is not yet supported.

### Client ID and Client Secret

These are the *Client ID* and *Client Secret* used for *API Key* logins.  They are ignored when using the *Password* login method.  See [Personal API Key for CLI Authentication](https://bitwarden.com/help/personal-api-key/) for more information.

### Two-step login method

Choose *Authenticator app*, *YubiKey OTP*, or *Email*.  *FIDO2* and *Duo* are not supported by the CLI.  This is ignored when using the *API Key* login method.  See [Two-step Login Methods](https://bitwarden.com/help/setup-two-step-login/) for more information.

### Unlock

Enabling this will prompt you to unlock your vault immediately after logging into Bitwarden, without invoking the workflow a second time.

### Touch ID

You can unlock your vault with Touch ID instead of entering your master password.  It does this by using *sudo* to store and retrieve your password in a secure location.  See [Using Touch ID](https://github.com/ajrosen/Bitwarden-Accelerator/wiki/Touch-ID) for details.

You will see a window that says `sudo is trying to execute a command as administrator`.  If you select Cancel you will be prompted for your system password instead.

<img width="372" alt="sudo" src="https://github.com/user-attachments/assets/ec32c44f-8bcd-4299-ab62-c2b3f3aa18df" />

If you select Cancel from the password entry window, you will be prompted for your Bitwarden master password.

### Favorites icon service

Choose a service to download favorites icons.  The default is ***None***; Bitwarden Accelerator will continue to show the default icon for all login items.

If you choose a service, icons will be downloaded in the background.  You can continue to use Bitwarden Accelerator while the icon cache is being populated.

N.B. The icon cache is removed when Bitwarden Accelerator's version changes.  Icons will be redownloaded the next time you list items in your vault.

### Vault timeout

How long Bitwarden can be inactive before timing out. *Inactivity* is determined by the time since invoking the workflow.

### Custom timeout

Sets the timeout value when *Vault timeout* is *Custom*.

### Vault timeout action

What Bitwarden will do once the vault timeout is reached.  Choices are **Lock vault** and **Logout**.

### Lock screen

Lock your vault when the screen is locked.  The default is **true**.

### Bitwarden server

The Bitwarden server hosting your vault.  The default is *bitwarden.com*, the US server.

### Downloads Folder

Where to save attachments downloaded from your vault.  The default is your Downloads folder.  If you leave this blank, Bitwarden Accelerator will ask you to choose a folder each time.

### Clipboard time

How many seconds Bitwarden Accelerator will keep your password (or other field) in the clipboard.  Afterwards, the previous contents of the clipboard are restored.

### Sync Interval

Bitwarden Accelerator will sync your vault when you load the worfklow if it has not been synced in this many minutes.

### Notifications

Uncheck this to keep Bitwarden Accelerator from displaying a notification when copying your password (or other field) to the clipboard.

### Workflow Keyword

Keyword used to bring up Bitwarden Accelerator's main menu

### Search Keyword

Keyword used to bring up Bitwarden Accelerator's search menu

### Archive Keyword

Keyword used to search archived items

### Trash Keyword

Keyword used to search deleted items

### Environment variables

Bitwarden Accelerator uses [environment variables](https://www.alfredapp.com/help/workflows/advanced/variables/#environment) for options that you will probably never need to change.

#### DEBUG

Setting DEBUG to *1* will make Bitwarden Accelerator write messages to a log file in the workflow's [data directory](https://www.alfredapp.com/help/workflows/script-environment-variables/).

Setting DEBUG to *2* will make Bitwarden Accelerator write messages [Alfred's debugger](https://www.alfredapp.com/help/workflows/utilities/debug/).

Setting DEBUG to *3* will make Bitwarden Accelerator write messages to both locations.

#### BWA_PATH

Set this if any of Bitwarden Accelerator's dependencies are installed in a location *not* checked by the workflow.  The format is the same as the `$PATH` variable — a list of directories separated by colons (`:`).

#### BWA_DEFAULT_ACTION

What happens when you select an item in the [Item List](#item-list) without a modifier.  Leave it empty (the default) to copy the password or TOTP code to the clipboard.  Set it to ***url*** to open the item's first URL in your default browser instead, the same as *Control + Command*.

Items without a web (*http* or *https*) URL, such as notes and cards, keep the default behavior.  *Shift + Command* still copies a login's password.

#### bwhost

The value for the *--hostname* option given to ***bw serve***. The default value is ***localhost***. See [Network](https://github.com/ajrosen/Bitwarden-Accelerator/wiki/Network) for reasons you might need to set this.

#### bwport

The value for the *--port* option given to ***bw serve***. The default value is ***8087***. See [Network](https://github.com/ajrosen/Bitwarden-Accelerator/wiki/Network) for reasons you might need to set this.

#### CURL_OPTS

Additional command-line options given to ***curl***. The value is inserted after `curl --connect-timeout 3 --max-time 5`. See [Network](https://github.com/ajrosen/Bitwarden-Accelerator/wiki/Network) for reasons you might need to set this, and the [curl man page](https://curl.se/docs/manpage.html) for available options.

If you chose to use any environment variables that cURL supports, you would add them as their own entries.

#### HOMEPAGE

The URL to Bitwarden Accelerator's README.

---

## Invoking

There are three ways to invoke Bitwarden Accelerator.

1. Using the Workflow Keyword (default: ***bw***) will provide a list of operations.  The list depends on whether you are logged into or logged out of Bitwarden, and whether your vault is locked or unlocked.
2. Typing the ***hotkey*** will start a search of your vault.  This is the same as choosing the **Search Vault** operation from the main menu.
3. As a Universal Action, you can view an item's fields directly in Alfred.

The default hotkey is ***Control-Command-L***, because the Bitwarden browser extension uses *Shift-Command-L*.  If you wish to change or disable the hotkey, open the workflow in *Alfred Preferences*.  The hotkey trigger is in the top-left corner.

### Archive

Using the Archive Keyword (default: ***.bwarchive***) will search archived items.

### Trash

Using the Trash Keyword (default: ***.bwtrash***) will list any deleted items.  Select an item to restore it.

---

## Main Menu

The options you see in the main menu depend on the state of your vault.

### Unauthenticated

If you are completely logged out of Bitwarden, you will see two options.

* **Login to Bitwarden**

Log into Bitwarden, with your vault *locked*.

* **Generate password**

Copies a random password to the clipboard.  It is 20 characters and includes uppercase letters, lowercase letters, numbers, and special characters.

* **View documentation**

Visit Bitwarden Accelerator's homepage

* **Configure Workflow**

Opens *Alfred Preferences* to the Bitwarden Accelerator configuration screen.

### Vault is locked

If you are logged in, but your vault is locked, you will see three options.

* **Unlock vault**

Unlocks your vault.

* **Logout of Bitwarden**

Locks your vault and logs out of Bitwarden.

* **Generate password**

Copies a random password to the clipboard.  It is 20 characters and includes uppercase letters, lowercase letters, numbers, and special characters.

* **View documentation**

Visit Bitwarden Accelerator's homepage

* **Configure Workflow**

Opens *Alfred Preferences* to the Bitwarden Accelerator configuration screen.

### Vault is unlocked

If your vault is unlocked, you will see many options.

* **Search Vault**

Lists all items in your vault.

* **Search Folders**

Shows a list of all the folders in your vault, then searches your vault for items in the selected folder.

* **Search Archive**

Lists all items in your archive.

* **Add item**

Adds a new login item to your vault.  You will be prompted for the item's *Name*, *Username*, and *Password*.

If your web browser is the front-most window, the default *Name* will be the active tab's domain name. See *[Supported browsers](#browsers)* below.

The default *Username* will be your Bitwarden email address.

The default *Password* will be a random password generated by Bitwarden using the same rules as *Generate password*.  The new password can also be copied to your clipboard as if it had been selected from the items list.

* **Lock Vault**

Locks your Bitwarden vault.

* **Set Default Vault**

Filter searches to a specific *Vault* (Organization), *My Vault*, or All Vaults.  Or, set the default Organization for future searches with the Command modifier on the next screen.

Note that changing this setting with the Command modifier will also revert *Default Collection* to *All Collections*.

* **Set Default Collection**

Filters searches to a specific *Collection*, or *All Collections*.  Or, set the default Collection for future searches with the Command modifier on the next screen.

* **Sync Vault**

Tells the workflow to synchronize your vault now.

* **Logout of Bitwarden**

Locks your vault and logs out of Bitwarden.

* **Manage favorites icons**

Opens a [new menu](#faviconsMenu) to manage the favorites icons cache.

* **Generate password**

Copies a random password to the clipboard.  It is 20 characters and includes uppercase letters, lowercase letters, numbers, and special characters.

* **View documentation**

Opens Bitwarden Accelerator's homepage where you can read the documentation, file a bug report, or simply say hello.

* **Configure Workflow**

Opens *Alfred Preferences* to the Bitwarden Accelerator configuration screen.

---

## Item List

All items in your vault or archive are shown, sorted by each item's *name*.  If your web browser is the front-most window, items that match the current tab's domain will be listed first.  Favorited items will be listed next, followed by all remaining items.

Supported browsers:

* WebKit
	* [Safari](https://www.apple.com/safari/)
	* [Chrome](https://www.google.com/chrome/)
	* [Edge](https://www.microsoft.com/edge)
	* [Opera](https://www.opera.com/opera)
	* [Opera GX](https://www.opera.com/gx)
	* [Arc](https://arc.net/)
	* [Brave](https://brave.com/)
	* [Opera Air](https:mark//www.opera.com/air)
	* [Orion](https://kagi.com/orion/)
	* [Vivaldi](https://vivaldi.com/)

* Firefox<sup>(3)</sup>
	* [Firefox](https://www.mozilla.org/)
	* [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/)
	* [Firefox Nightly](https://www.mozilla.org/firefox/nightly)
	* [Firefox ESR](https://www.firefox.com/browsers/enterprise/)
	* [Floorp](https://floorp.app/)
	* [Mullvad](https://mullvad.net/en/browser)
	* [Waterfox](https://www.waterfox.com/)
	* [Zen](https://zen-browser.app/)

* Chromium
	* [Aloha](https://alohabrowser.app/)
    * [Aside](https://aside.com/)
	* [Blisk](https://blisk.io/)
	* [BrowserOS](https://www.browseros.com/)
	* [Comet](https://www.perplexity.ai/comet)
	* [Epic](https://epicbrowser.com/)
	* [Ghost](https://ghostbrowser.com/)
	* [Helium](https://helium.computer/)
	* [NAVER Whale](https://whale.naver.com/)
	* [Shift](https://shift.com/)
	* [SigmaOS](https://sigmaos.com/)
	* [Ulaa](https://ulaa.com/)
	* [ungoogled chromium](https://ungoogled-software.github.io/)

* Miscellaneous
	* [iCab](https://www.icab.de/)
	* [iTerm2](https://iterm2.com/)

The default behavior when selecting an item depends on its *type*.

* **Logins**

Copy a login item's password to the clipboard.  Use these modifiers to copy other fields instead.

|Modifiers|Action|
|-|-|
|None|Copy password or TOTP code to the clipboard (see *Automatic field rotation* below), or open the first URL (see [BWA_DEFAULT_ACTION](#bwa_default_action))|
|Control|Copy username to the clipboard|
|Shift|Copy TOTP code to the clipboard|
|Shift + Command|Copy password to the clipboard|
|Command|Copy notes to the clipboard|
|Option|Opens a new menu with additional actions|
|Fn|Show all fields in a dialog window|
|Control + Command|Open the first URL in your default browser|
|Command + Option|View all fields in Alfred|
|Control + Shift|Paste username, press tab, paste password|
|Control + Shift + Command|Paste username, press return, paste password|

*Automatic field rotation*

When selecting the *same* login item within *Sync Interval* seconds, and the *password* was the last field copied, the *TOTP code* will be copied to the clipboard instead of the password.  Using the *Shift* modifier applies the same rule in reverse.  If the *TOTP code* was the last field copied, the *password* will be copied to the clipboard.

* **Secure notes**

The note is copied to the clipboard, as if the *Command* modifier were used.

* **Cards**
* **Identities**

All fields will be shown in a dialog window, as if the *Fn* modifier were used.

* **SSH Keys**

The private key is copied to the clipboard.

---

## More Menu

* **Move item to a different folder**

Moves the item to the Folder you select and syncs your vault.

* **Move item to a different vault**

Move the item to the Vault you select and syncs your vault.  After selecting the vault, select one Collection for the item.  Items cannot be moved to *My Vault*.

* **Mark/Unmark Favorite**

Marks or unmarks the item as a *Favorite* and syncs your vault.

* **Archive/Unarchive item**

Moves an item to the archive, or restores it from the archive.

* **Download Attachments**

If an item has attachments, this will show you a list with their names and sizes.  Select one to save that attachment to the *Downloads Folder*.

* **Edit Item**

Lets you edit or remove the username, password, TOTP or name of the item.  You can add, edit, or remove the item's URIs.

New passwords can be randomly generated by Bitwarden using the same rules as *Generate password*.

* **Delete Item**

Deletes the item from your vault.

You will get a warning that **THIS ACTION CANNOT BE UNDONE**.  This is not actually true; the item is moved to your vault's [***Trash***](#trash).

---
## Edit Item Menu

* **Username**

Change or delete the item's username field.

* **Password**

Change or delete the item's password field.

* **Random Password**

Changes the item's password withtout prompting.  The new password will be one randomly generated by Bitwarden using the same rules as *Generate password*.

* **TOTP**

Change or delete the item's authenticator key used for 2-step verification.

* **Name**

Change or delete the item's name.

* **URI**

Manage the item's URIs.  Change or delete an existing URI, or add a new URI.  Match detection for new URIs will be *Default*.

---
## Managing favorites icons

The *Managing favorites icons* menu has three options.

* **Delete cache**

This completely removes the icons cache.  Icons will be redownloaded the next time you list items in your vault.

* **Fetch icons**

If there is no icons cache, Bitwarden Accelerator will automatically try to download icons using your chosen service.

You can use this menu option to refresh the icons at any time.  It will (attempt to) download any favorites icons that are missing.  Any vault item that has been modified since its icon was last downloaded will also have its icon redownloaded.  I.e., if a vault item is newer than the icon, fetch its icon.

* **Choose icon service**

This will open *Alfred Preferences* to the configuration screen.  Bitwarden Accelerator supports five services that you can use to download favorites icons.

1. Bitwarden
1. DuckDuckGo
1. Favicone
1. Google
1. Icon Horse

---

## Reporting Bugs

When reporting bugs, please include the following information:

- Version of Bitwarden Accelerator
- Version of Bitwarden CLI (`bw --version`)
- Version of jq (`jq --version`)
- What you are trying to do
  - What result you are getting
  - What result you are expecting

---
1. *If the [Bitwarden CLI](https://bitwarden.com/help/cli/) is not installed, Bitwarden Accelerator will ask to install it using [Homebrew](https://brew.sh) or [MacPorts](https://ports.macports.org/).  [Homebrew](https://brew.sh) or [MacPorts](https://ports.macports.org/) must already be installed.*
2. *macOS 15.1 (Sequoia) includes jq, so it is not neccessary to install separately.*
3. *Integration with Firefox browsers requires the [Alfred Integration extension](https://addons.mozilla.org/en-US/firefox/addon/alfred-launcher-integration).*
