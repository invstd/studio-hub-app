# studio Hub

studio Hub is a small Mac menu-bar app for studio. Through it you open your
studio projects' surfaces (Foundry, Showcase, Canvas, Drafts, Storybook and
the prototype), and start or stop them. It also keeps the studio hub running in
the background, and brings back what was running after a restart.

This repository only holds the releases. The app's code lives in the studio
repository.

**Download:** [the latest release](https://github.com/invstd/studio-hub-app/releases/latest)
(`studio-hub-<version>.dmg`)

---

## Before you start

- **A Mac** with macOS 13 or newer, Apple Silicon or Intel. On macOS 14 and
  newer the menu also has section headings and tooltips.
- **Node.js 20 or newer.** Check with `node -v`. If it's missing, install it
  from [nodejs.org](https://nodejs.org) or with `brew install node`.
- **Access to the Inverse Studio GitHub organisation and npm packages.**
  Ask your studio lead for it if you don't have it yet.

Set things up in this order. Each step needs the one before it.

## 1. Log in to npm

studio's packages are private, so npm needs your login once:

```sh
npm login
```

Check it with `npm whoami`, which should print your npm user name.

## 2. Install the studio command

```sh
npm install -g @inversestudio/studio-cli
```

Check it with `studio --version`.

## 3. Get a project

Clone a project that uses studio (a design system or a product), then install
its packages. That also installs the project's own studio kit:

```sh
git clone <the project's repository URL>
cd <project>
npm ci
```

## 4. Trust the project

The hub runs a project's code on your Mac only once you've trusted the
project. Do this in your own Terminal (it refuses to run from an agent or a
script):

```sh
cd <project>
studio trust
```

Other checkouts (git worktrees) of a trusted project are trusted too.

## 5. Add the project to the hub

```sh
cd <project>
studio hub add
```

The project gets its own address, such as
`http://showcase.<project>.localhost:7070`, and its own ports.

## 6. Install the app

1. Open the downloaded `studio-hub-<version>.dmg`.
2. Drag **studio Hub** into **Applications**.
3. Open it from Applications. The studio icon appears in the menu bar, not
   in the Dock.

The app is signed and notarised by Apple, so macOS opens it without a warning.

At its first start the app:

- installs two login items in `~/Library/LaunchAgents`: one starts the hub,
  the other starts the app itself;
- starts the hub on port 7070, using the newest studio kit among your trusted
  projects.

## 7. Use it

Click the studio icon in the menu bar. Each project shows its surfaces:

- **Open** a running surface in your browser.
- **Start** or **Stop** surfaces, or start everything at once.
- **Documentation** opens the studio documentation.
- **Show log** opens the hub's log in Console.
- **Restart hub** restarts the hub. The surfaces that were running come back.

The icon dims while the hub isn't answering.

## Settings

All settings are in the menu under **Settings**:

| Setting | What it does |
|---|---|
| Browser | Which browser opens surfaces and the documentation. |
| Start the hub at login | Keeps the hub running: it starts at login and again after a crash. |
| Open studio Hub at login | Starts this app at login. |
| Bring back running surfaces | After a restart or crash, starts what was running before. |
| Hide projects that can't start | Hides projects that have nothing to start. |
| studio kit for the hub | **Automatic** uses the newest kit among your trusted projects. You can also choose a kit folder. |

## Updates

The app looks for a new version once a day. When there is one, the menu shows
**Install studio Hub <version> and restart**. You can also click **Check for
updates…** at any time. Updates are signed: the app refuses one that doesn't
carry studio Hub's signature.

The app updates itself. The studio kit the hub runs, and each project's own
kit, are updated in their projects (`npm ci` after a pull). After that, click
**Restart hub** so the hub uses the new kit.

## When something doesn't work

| What you see | What to do |
|---|---|
| "No studio kit in a trusted project" | Do steps 3 and 4: a project, its `npm ci`, and `studio trust`. |
| A project shows but nothing can be started | Hover the project: the tooltip says why (no dev scripts, or its surfaces are turned off in `studio.config.json`). |
| Stop is greyed out | That surface was started outside the hub, for example with `npm run dev` in Terminal. Stop it there. |
| The icon stays dim | Click **Start hub**. If that doesn't help, open **Show log** and look at the last lines. |
| `npm ci` fails with 401 or 404 | Run `npm login` again (step 1). |

## Uninstall

1. In **Settings**, turn off **Start the hub at login** and **Open studio Hub
   at login**. This removes both login items; the hub stops at your next
   logout.
2. Quit studio Hub and drag it from Applications to the Bin.
3. If you like, delete its settings in
   `~/Library/Application Support/io.inversestudio.studio-hub`.

The hub's own data in `~/.studio` stays. It belongs to the `studio` command.
