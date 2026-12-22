# Third-party notices

Dune Pulse is published by FerreTech Interactive LLC under its own terms ([LICENSE.md](https://github.com/DuneDocker-app/dune-pulse/blob/main/LICENSE.md)). It includes, or is based on, the third-party work listed below, under that work's own license.

## Microsoft .NET Desktop Runtime

Dune Pulse runs on Microsoft's .NET Desktop Runtime 10. Setup downloads it from Microsoft, unchanged, only when it's missing and you agree. It is Microsoft's software under Microsoft's license for .NET ([dotnet/core LICENSE](https://github.com/dotnet/core/blob/main/LICENSE.TXT)).

The Windows bindings built into the app for the Blueprints 3D view (`Microsoft.Windows.SDK.NET`, `WinRT.Runtime`, the C#/WinRT projection of the Windows SDK) are Microsoft's, under the MIT License ([microsoft/CsWinRT LICENSE](https://github.com/microsoft/CsWinRT/blob/master/LICENSE)).

## Blueprint Studio renderer (TOOLS › Blueprints, 3D view)

Until December 2026 the 3D view showed bases with Blueprint Studio's renderer and page script (kept in the repository as the reference for the native view and its piece catalogue; it is no longer built into Dune Pulse), as built for the Dune Docker Blueprint Installer (`src/DunePulse/Assets/BlueprintViewer/studio-viewer.js`, unchanged but for one line added at the end that hands Dune Pulse's page the renderer, its storey lookup cached for Dune Pulse's read-only view so that large bases load faster, and its walk mode turned on for that view; where it came from is in the README beside it). Blueprint Studio and the installer are part of the Dune Docker project, by Red-Blink, the same project as Dune Pulse; their use here was agreed on 2026-11-25. The renderer downloads each piece's model from blueprints.dunedocker.app only after you turn the 3D view on.

It includes three.js, whose notice is kept inline in that file. The native 3D view (`src/Pulse.Blueprint3D`) ports parts of three.js r185 to draw bases the same way: the standard material's lighting, shadow filtering, AgX tone mapping and fog shader code (`Blueprint.hlsl`), its precomputed environment lookup table (`DfgLut.cs`), and the geometry of its plane and sphere shapes. The same notice covers them:

```
The MIT License

Copyright © 2010-2026 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

## Draco 3D decoder (TOOLS › Blueprints, 3D view)

`draco_wasm_wrapper.js` and `draco_decoder.wasm` unpack the compressed piece models. Draco is Copyright 2017 The Draco Authors (Google), under the Apache License, Version 2.0 ([google/draco LICENSE](https://github.com/google/draco/blob/main/LICENSE)). The files are kept unchanged in the repository as the reference for the port below; since December 2026 they are not built into Dune Pulse.

`src/Pulse.Blueprint3D/Draco/DracoDecoder.cs` is a C# port of Draco's mesh decoder, written from its published bitstream specification and the behaviour of its reference decoder, for drawing the models without a browser. It is under the same Apache License, Version 2.0, and its header says how it differs from Draco's C++ decoder.

## meshoptimizer decoders (TOOLS › Blueprints, 3D view)

`src/Pulse.Blueprint3D/Meshopt/MeshoptDecoder.cs` is a C# port of the vertex, index and filter decoders of meshoptimizer 1.3, for models compressed with EXT_meshopt_compression or KHR_meshopt_compression. `tests/Pulse.Checks/Meshopt/vectors.bin` holds test data made with meshoptimizer's encoders. meshoptimizer is under the MIT License:

> MIT License
>
> Copyright (c) 2016-2026 Arseny Kapoulkine
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
