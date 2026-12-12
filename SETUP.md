# Set up Github Connect with the Github Connect Helper

> The latest version of this guide is at **[qaemdev.com/guides/github-connect-setup](https://qaemdev.com/guides/github-connect-setup)**.

Github Connect puts your GitHub notifications, pull requests, Actions runs, issues and contribution graph on the XENEON EDGE. The widget gets its data through the Github Connect Helper, a free app for Windows, which also holds your GitHub sign-in. You install the helper, import the widget, then approve a code on github.com: there's no password to type and no token to paste.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE** with **iCUE 5.45 or newer**, on Windows.
> - **The Github Connect Helper**, free. Step 1 installs it.
> - **A GitHub account.**

## Step 1: Install the Github Connect Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Github Connect Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/github-connect-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Github Connect Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Github Connect before, your settings and sign-in carry over: they live in `%LOCALAPPDATA%\QaemHub\data\github`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought Github Connect on qaemdev.com, it's under [Account → Downloads](https://qaemdev.com/account/downloads). The [product page](https://qaemdev.com/products/github-connect) links to both.
2. Double-click the file, and iCUE imports it.
3. If nothing happens, open iCUE, go to the **Widgets** section for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Drag **Github Connect** onto a screen area of your EDGE. It lays itself out for any size, horizontal or vertical.

Its settings appear beside the layout in iCUE. Pick a **Widget type**: **Notifications**, **Pull requests**, **Actions runs**, **Issues**, **Repository**, **Contributions** or **Profile**. Then pick a **Design**: **List**, **Glance**, **Cards** or **Terminal**. Add the widget more than once to give each copy its own job.

## Step 4: Allow the widget

The first time the widget reaches the helper, a small window from the Github Connect Helper asks whether **Github Connect** may use it, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: every copy of Github Connect shares the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the address of the Github Connect Helper on your own PC.

## Step 5: Connect GitHub

On the EDGE, tap **Connect GitHub**.

1. GitHub's device page opens in your PC's browser, and the widget shows a code and a QR code.
2. Enter the code on github.com, or scan the QR code with your phone and approve there.
3. Approve QaemDev. The widget shows **Connected as @yourname** and loads your data.

If the browser didn't open, tap **Open on this PC**, or go to the address shown on the widget and enter the code.

## Make each copy yours

Tap the gear in the widget's header to open its **Settings**. The **Show** tab holds what iCUE can't: the kind of notification (reviews, mentions, CI and more), your pull requests or the ones waiting for your review, which issues, and up to six repositories for Actions runs, with a branch and only failed or running runs if you like. With no repositories picked, Actions shows the three you pushed to last.

**Behaviour** sets what a tap and a hold do, and how often the widget refreshes. **Colours** has your own colours for passing, failing, running and unread. The **GitHub** tab shows who you're signed in as, how many GitHub calls are left this hour, and **Disconnect**.

## What it can access

When you connect, GitHub asks for three permissions:

- **`read:user`**: your profile and contribution graph.
- **`notifications`**: your notifications, and marking them read.
- **`repo`**: your repositories, including private ones, for pull requests, issues and Actions runs, and re-running a run.

GitHub's `repo` permission covers more than the widget uses. The helper only sends GitHub the requests the widget needs: reading these feeds, marking notifications read and re-running an Actions run. The widget can't make any other request.

The sign-in stays in the Github Connect Helper, encrypted on your PC. The widget never sees it, and only widgets you allow can use it. The helper talks to GitHub directly from your PC.

## Good to know

- **Tap and hold.** By default a tap opens the item on GitHub and a hold marks a notification read. Holding a finished Actions run re-runs it, only its failed jobs when it failed. The widget asks first.
- **Live runs.** Running Actions runs refresh every 20 seconds. Notifications wait as long as GitHub asks, and everything else follows the refresh you pick.
- **GitHub's hourly limit.** GitHub allows 5,000 calls an hour per account. The helper asks once for every copy that shows the same thing, and only fetches again when something changed.
- **Disconnect** in the widget's **GitHub** tab forgets the sign-in on your PC. To revoke QaemDev's access as well, go to **Settings → Applications** on github.com.

## Troubleshooting

### The widget says Qaem Hub isn't running

The Github Connect Helper isn't running. Open **Github Connect Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### It says Turn on Github Connect in Qaem Hub

The widget can't find the Github Connect Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### It says Update Qaem Hub

Your Github Connect Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/github-connect-helper/releases/latest) and run it.

### It says Not allowed

The widget was denied in the helper's window, or nobody answered in time. If nobody answered, tap **Ask again**. If you denied it, open **Github Connect Helper** from the Start menu and reset the allowed widgets, then allow it.

### The code ran out, or the sign-in was declined

Codes are valid for a limited time. Tap **Connect GitHub** again for a fresh one.

### It says Sign in to GitHub again

GitHub no longer accepts the sign-in, for example because the access was revoked on github.com. Tap **Connect again** and approve a new code.

### Private repositories are missing, or re-running doesn't work

Your sign-in predates a permission the widget now uses. The **GitHub** tab in Settings says which one is missing. Tap **Connect again** there.

### GitHub's hourly limit is used up

Every Github Connect on your PC shares one hourly allowance. The widget comes back on its own when GitHub resets it. A slower refresh in **Behaviour** helps if it happens often.

### It says Can't reach GitHub

Your PC can't reach GitHub right now. Check your connection, then tap **Try again**.
