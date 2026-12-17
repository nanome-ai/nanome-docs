---
title: Deep Linking
---

# Deep Linking

Deep linking (also known as application protocol): a way for 3rd party applications to construct a URL that automatically launches Nanome with various parameters, files, and scripts programmatically.

An example: a Molecular Database Partner or customer's internal web application with a button to "Open in Nanome" for a single or specific set of molecules. Clicking the button would prompt the user to launch the pre-installed Nanome Application and immediately load the files into the corresponding Nanome room.

Requirements and limits:

1. The deep linking/app protocol requires the Nanome application to be downloaded and requires Windows registry binding. So, to use this method, install Nanome Classic with the Windows installer from the [Nanome Classic downloads](https://nanome.ai/versions#classic).

2. All-in-one headsets: supported only through the Nanome in-VR web browser.

## Use cases

- Loading a single file

> For a scientist on a web page showing a single molecule or project with information about it, clicking the "Open in Nanome" button would launch Nanome and automatically load in a PDB, Nanome/PyMOL session file, or any of our supported file types.

<a href="https://open.nanome.ai/#/W3sidHlwZSI6ImxvYWQiLCJzb3VyY2VzIjpbeyJ0eXBlIjoiaHR0cCIsInBhdGgiOiJodHRwczovL2ZpbGVzLnJjc2Iub3JnL2Rvd25sb2FkLzZMVTcuY2lmIn1dfV0=" class="btn">Open a single file in Nanome</a>

- Loading multiple files

> On a web page that has many ligands and a protein, a scientist could select several compounds and click "Open in Nanome". The Nanome application would then launch, automatically loading in the ligands aligned to the protein.

<a href="https://open.nanome.ai/#/W3sidHlwZSI6ImxvYWQiLCJzb3VyY2VzIjpbeyJ0eXBlIjoiaHR0cCIsInBhdGgiOiJodHRwczovL2ZpbGVzLnJjc2Iub3JnL2Rvd25sb2FkLzZMVTcuY2lmIn0seyJ0eXBlIjoiaHR0cCIsInBhdGgiOiJodHRwczovL2ZpbGVzLnJjc2Iub3JnL2Rvd25sb2FkLzVDRU8uY2lmIn1dfV0=" class="btn">Open multiple files in Nanome</a>

- Run a script

> A scientist can click a button in the web browser and it would load and run a Nanome Macro (written in Lua) in the room and apply changes such as changing the molecular representation for the secondary structure. See [the Lua script](#run-script-functions-lua-directly) below.

<a href="https://open.nanome.ai/#/W3sidHlwZSI6InNjcmlwdCIsInNjcmlwdCI6IlxuICAgICAgICAgICAgZnVuY3Rpb24gbWFpbiAoKVxuICAgICAgICAgICAgICAgIGlmIExpc3RfTGVuZ3RoKFNlbGVjdGlvbl9HZXRDb21wbGV4ZXMoKSkgPD0gMCB0aGVuXG4gICAgICAgICAgICAgICAgICAgIHJldHVybiBcIkVycm9yOiBObyBTdHJ1Y3R1cmUgU2VsZWN0ZWRcIlxuICAgICAgICAgICAgICAgIGVuZFxuICAgICAgICAgICAgICAgIENvbW1hbmRfU2V0UmliYm9uc1JlbmRlcihcInNlY29uZGFyeS1zdHJ1Y3R1cmVzXCIpXG4gICAgICAgICAgICAgICAgQ29tbWFuZF9TZXRTdXJmYWNlc1RyYW5zcGFyZW5jeSgwLjUpXG4gICAgICAgICAgICAgICAgQ29tbWFuZF9Db2xvcmluZ0F0b21zQm9uZHMoXCJkZWZhdWx0XCIsIG5pbCwgbmlsLCB0cnVlKVxuICAgICAgICAgICAgICAgIENvbW1hbmRfQ29sb3JpbmdSaWJib25zKFwiZGVmYXVsdFwiKVxuICAgICAgICAgICAgICAgIENvbW1hbmRfQ29sb3JpbmdTdXJmYWNlcyhcImRlZmF1bHRcIilcbiAgICAgICAgICAgICAgICByZXR1cm4gXCJTdWNjZXNzXCJcbiAgICAgICAgICAgIGVuZCJ9XQ==" class="btn">Run a script in Nanome</a>


## Usage

### Constructing the URL

Start each URL with `nanome:///`, followed by the base64-encoded JSON of your commands.

An example URL:

```text
nanome:///<base64-payload>
```

On a PC with Nanome installed by the PC Setup Installer, enter this URL in a browser to launch Nanome through the protocol registered in Windows. In Nanome's in-VR web browser, the commands run directly.

Note: the 3rd forward-slash (`/`) in the URL is intentional and important.

To create the URL, first create the commands JSON. For example, to load the protein mmCIF file of PDB 6LU7 (SARS-CoV-2 main protease):

```js
const commands = [
    {
        type: "load",
        sources: [
            {
                type: "http",
                path: "https://files.rcsb.org/download/6LU7.cif"
            }
        ]
    }
]
```

Next, stringify the JSON and base64 encode it (btoa), then execute it using the window.open() function:

```js
const deepLink = "nanome:///" + btoa(JSON.stringify(commands))
window.open(deepLink)
```

To enable your web platform to automatically push data to Nanome as described, wrap this entire thing into a function to be triggered on a button press in javascript.

If you are accessing the button from inside the Nanome in-VR web browser, you only need the link. To detect if the source of the request is coming from the Nanome in-VR web browser, look at the UserAgent for the website requests and check for the Nanome version.

Example button:

<a href="nanome:///W3sidHlwZSI6ImxvYWQiLCJzb3VyY2VzIjpbeyJ0eXBlIjoiaHR0cCIsInBhdGgiOiJodHRwczovL2ZpbGVzLnJjc2Iub3JnL2Rvd25sb2FkLzZMVTcuY2lmIn1dfV0=" class="btn">Open in Nanome Example Button</a>

Alternatively, pass it through Nanome's landing page by adding the base64 part of your link (everything after nanome:///) to the end of https://open.nanome.ai/#/.

An example:

<a href="https://open.nanome.ai/#/W3sidHlwZSI6ImxvYWQiLCJzb3VyY2VzIjpbeyJ0eXBlIjoiaHR0cCIsInBhdGgiOiJodHRwczovL2ZpbGVzLnJjc2Iub3JnL2Rvd25sb2FkLzZMVTcuY2lmIn1dfV0=" class="btn">Open using Nanome landing page</a>


## Code Examples

### Loading multiple files (one from local and one from a direct link)

```js
const commands = [
    {
        type: "load",
        sources: [
            {
                type: "file",
                path: "C:\\Users\\<User>\\<PATH>\\6LU7.cif"
            },
            {
                type: "http",
                path: "https://files.rcsb.org/download/6LU7.cif"
            }
        ]
    }
]

const deepLink = "nanome:///" + btoa(JSON.stringify(commands))
window.open(deepLink)
```

### Run script functions (Lua) directly

Run Nanome Macro (Lua) commands directly in the JSON. For supported Macro Script commands, see the [Nanome Macro documentation](https://github.com/nanome-ai/nanome-macros/blob/master/Documentation/API.md).

```js
const commands = [
    {
        type: "script",
        script: `
            function main ()
                if List_Length(Selection_GetComplexes()) <= 0 then
                    return "Error: No Structure Selected"
                end
                Command_SetRibbonsRender("secondary-structures")
                Command_SetSurfacesTransparency(0.5)
                Command_ColoringAtomsBonds("default", nil, nil, true)
                Command_ColoringRibbons("default")
                Command_ColoringSurfaces("default")
                return "Success"
            end`,
    }
]

const deepLink = "nanome:///" + btoa(JSON.stringify(commands))
window.open(deepLink)
```

### Load files and run a script

```js
const commands = [
    {
        type: "load",
        sources: [
            {
                type: "file",
                path: "C:\\Users\\<User>\\<PATH>\\1a9l.cif"
            },
            {
                type: "http",
                path: "https://files.rcsb.org/download/6LU7.cif"
            }
        ]
    },
    {
        type: "script",
        script:`
            function main()
                Selection_All()
            end`
    }
]

const deepLink = "nanome:///" + btoa(JSON.stringify(commands))
window.open(deepLink)
```

## Additional Notes

- Support on all-in-one devices through the Nanome in-VR web browser, which catches the data/type and handles it. No support on the all-in-one VR/AR devices' native browser, because those don't expose the necessary browser APIs.
- Store sequential commands in a collection that implies order.
- A prompt to clear your existing room when opening a Session file (Nanome, PyMOL, MOE, Maestro) or Spatial recording, if you already have Nanome open.
