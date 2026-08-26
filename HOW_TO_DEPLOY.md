# Deploying TREES Field Capture as a mobile application

**Forestry Commission of Zimbabwe · Research and Training Division**
Copyright © 2026 Pomerayi Mutete. All rights reserved.

---

## 1. Why bother

Opened as a downloaded file, the form has two faults that cannot be fixed from inside it.

| Fault | Cause |
|---|---|
| The telephone will not give it a position | Chrome only gives a position to a page served over `https` |
| A day's work can disappear | A downloaded file's address changes, and entries are kept against the address |

Installing it as an application cures both, because an installed application has a fixed
address and is served over `https`. It also gains its own icon, opens without the browser bars,
and works with no connection at all once installed.

This has been tested, not assumed: served properly, the position reads to four metres, entries
survive a reload, and the whole form opens with the network switched off.

## 2. What is in this folder

    index.html          the form itself
    manifest.json       what makes it installable
    sw.js               what makes it work offline
    icon-192.png        home screen icon
    icon-512.png        larger icon
    icon-maskable.png   icon for telephones that crop to a circle

All six files must sit together in one folder. About 100 KB in total.

## 3. The four ways to deploy it, best first

### Route A. A free static host over https  ·  RECOMMENDED

Upload the six files to any host that serves over `https`. Netlify Drop, GitHub Pages and
Cloudflare Pages all do this at no cost and without a server to maintain.

The officer opens the address once, on any connection, and taps **Install** or **Add to Home
screen** when Chrome offers it. From that moment the telephone needs no connection ever again.

  Cost         nothing
  Data used    about 100 KB, once per telephone
  Maintenance  upload the new files when a version is issued
  Best for     the national rollout

The address should be printed on the training handout so an officer can type it in the room.

### Route B. Inside the Commission's own website

The same six files placed in a folder of an existing Commission site, for example
`forestry.co.zw/trees/`. Identical result, and it carries the Commission's own name, which
matters when officers are asked to install something on their telephone.

Ask whoever maintains the site to place the folder and confirm the address begins `https`.

### Route C. Served from the registry over the office network

Put the folder in the registry's `static` directory and open it at the address the Setup page
shows. This needs no internet at all.

The catch is that `http://192.168.x.x` is not a secure address, so the position will still be
refused unless each telephone has that address permitted under `chrome://flags`, and the page
will not open once the telephone leaves the office network. Useful for demonstrating in a
training room, not for the field.

### Route D. A packaged application file

The form can be wrapped into an installable `.apk` with Capacitor or Cordova and sideloaded
onto each telephone, or published through the Play Store.

  Sideloading    needs "install from unknown sources" on every telephone, which some
                 office equipment policies forbid
  Play Store     a developer account, an organisational identity, and a review process
  Maintenance    a rebuild and a redistribution for every change

This is worth doing only if the Commission decides the field form is a permanent product with
someone assigned to maintain it. Route A gives the same result on the telephone for none of the
work.

## 4. Installing it on an officer's telephone

1. Open the address in **Chrome**.
2. Where a bar appears offering to install, tap **Install**. Otherwise use the menu and
   **Add to Home screen**.
3. Open it from the new icon, not from Chrome.
4. Allow location when it asks. It asks once.
5. Record one test planting, close the telephone entirely, reopen from the icon, and check the
   planting is still on the Saved tab.
6. Delete the test planting.

Step five is the one that matters. A telephone is ready only when it has passed it.

## 5. Issuing a new version

Upload the new files over the old ones, and change the line near the top of `sw.js`:

    var CACHE = "trees-field-capture-v5.5";

to the new version. Telephones take the new form the next time they are opened with a
connection, and discard the old copy by themselves. Nothing has to be reinstalled and no
officer entries are touched.

Where that line is not changed, telephones keep serving the old form from their copy and
nobody notices for a season.

## 6. What is not affected

Officer entries live in the telephone's own storage against the address of the application. They
are not on any server, they are not visible to the Commission until the officer exports the file,
and no part of this deployment sends them anywhere.
