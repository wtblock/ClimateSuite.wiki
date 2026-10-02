# Downloading Climate Suite
Climate Suite is released as a zip file containing a `portable workspace` that contains:
```
Climate/
    bin/
    Books/
    cache/
    Images/
    Markdown/
    USHCN/
    ClimateUSHCN.db
    ushcn-v2.5-stations.txt
    ce.cmd
    ImportUSHCN.cmd
    QueryUSHCN.cmd
    lc.cmd
    OpenCE.cmd
    SynchClimate.cmd
    UpdateBIN.cmd
```
### Portable Workspace
Climate Suite uses a self‑contained workspace design: everything you need is included in the ZIP file, and all tools run directly from the extracted folder. There is no installation process, no registry changes, and no system configuration required. This makes the suite fully portable—easy to move, back up, or place on any drive.

For example, when a Climate Explorer references an image in your workspace, it does it using relative notation:

- ".\images\your image.png", and not
- "c:\documents\climate\images\your image.png"

If you backup your workspace to a cloud drive, SSD, or another computer, the relative notation is guaranteed to work, but there is no assurance the original path will be present in the new location.

### GitHub Home Page
The software is available on GitHub:

![](<images/GitHub Home Screen.png>)

On the bottom right of the screen shot, is a link to the Climate Suite repository. Click on the link and the following page will be displayed:

![](<images/GitHub Climate Suite.png>)

On the left side of the page are folders of the original source code for the applications in the Climate Suite. On the right hand side of the page is a block labeled **Releases** and right below that label is a link to the Climate Suite release. Clicking on that link takes you to this page:


