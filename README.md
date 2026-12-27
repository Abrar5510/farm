# farm (Agricool)

An incomplete Unity WebGL export of a project named "Agricool" (version 0.1). There is no source here, only build output.

## Status

**It does not run as committed.** `Testbuild/index.html` loads `Build/Testbuild.data.gz`, the file holding the scenes and assets, and that file is not in the repository. No hosted demo is available.

To make it playable, rebuild from the Unity project, or add the matching `Testbuild.data.gz` from the same build to `Testbuild/Build/`.

The files are gzip-compressed, so the web server must then send `Content-Encoding: gzip` for them. Opening `index.html` from disk will not work.

## Contents

- `Testbuild/index.html` the player page
- `Testbuild/Build/` loader, framework and WebAssembly
- `Testbuild.framework.js.gz` a second copy of the framework file
