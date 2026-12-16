# virtual-gpu-lut-box

virtual-gpu-lut-box turns a computer into a LUT box that live grading
software controls over the network. A LUT, or lookup table, is a color
transform stored as a grid of output colors: for a 3D LUT, one entry for
each point in a cube of input colors. Grading software sends a new LUT
every time the colorist changes the grade. This package receives each one
and publishes it as a GPU texture, so a real-time renderer or media server
on the same computer can apply it in a shader. The grade then runs on the
GPU beside the content, instead of in a hardware box between the source
and the display.

The package keeps the LUT in 32-bit floating point from the network to the
GPU. It never rounds to 8 bits, so values outside the 0 to 1 range survive,
which HDR and creative LUTs depend on. It accepts a cube of any size, from
small preview LUTs to 64×64×64 and beyond, and adapts the texture to each
LUT as it arrives.

## How it works

The grading software speaks OpenGradeIO, the network protocol that
[Pomfort Livegrade](https://pomfort.com/livegrade/) uses to drive LUT
boxes. virtual-gpu-lut-box listens for it on TCP port 8089 and decodes each
LUT it receives.

A shader samples a 3D LUT most easily from a 2D image, so the package lays
the cube out as a Hald image. The image holds one square slice of the cube
for each blue level, placed side by side. A 33×33×33 LUT becomes an image 1089 pixels
wide and 33 high, and a 64×64×64 LUT becomes one 4096 by 64. The image is
RGBA in 32-bit float, with alpha fixed at 1.

The image leaves the package through a texture-sharing framework, which
hands a GPU texture from one program to another on the same computer
without a copy through the CPU. On Windows that framework is
[Spout](https://spout.zeal.co/), and on macOS it's
[Syphon](http://syphon.v002.info/). Linux has no equivalent, so the package
doesn't run there.

Each texture is published as a named stream. Grading software can address
several channels on one LUT box, and each channel gets its own stream,
named `vglb-lut-<channel>`. A LUT that names no channel goes to the base
stream, `OpenGradeIO-LUT` unless you choose another name.

The server runs in a separate process, and each grading connection gets its
own thread. Network traffic therefore never stalls the program that embeds
the server.

## Installation

virtual-gpu-lut-box needs Python 3.11 and [uv](https://docs.astral.sh/uv/).
It requires 3.11 exactly, because that's the Python that TouchDesigner
2023.x embeds. Clone the repository and install the dependencies:

```bash
git clone https://github.com/Fuse-Technical-Group/virtual-gpu-lut-box
cd virtual-gpu-lut-box
uv sync
```

The package isn't published to PyPI. To use it from another uv project,
add it from Git instead:

```bash
uv add git+https://github.com/Fuse-Technical-Group/virtual-gpu-lut-box
```

Either way, uv installs the texture-sharing dependencies that your
operating system needs. Those are Spout on Windows, and Syphon with Metal on
macOS.

## Usage

### Run the server

Start the server from the clone. It listens on every network interface,
port 8089:

```bash
uv run virtual-gpu-lut-box
```

`vglb` is a short alias for `virtual-gpu-lut-box`. The command takes these
options:

| Option | Effect |
| --- | --- |
| `--host` | Address to listen on. Defaults to `0.0.0.0`, every interface. |
| `--port` | Port to listen on. Defaults to `8089`. |
| `--stream-name` | Name of the base stream. Defaults to `OpenGradeIO-LUT`. |
| `--info-logging` | Logs each LUT and connection. |
| `-v`, `--verbose` | Logs debug detail. |
| `--info` | Prints the platform and its texture backend, then exits. |
| `--version` | Prints the version, then exits. |

For example, to accept connections only from the same computer, and to
name the base stream after your project:

```bash
uv run virtual-gpu-lut-box --host 127.0.0.1 --stream-name MyProject-LUT
```

OpenGradeIO has no authentication, so anyone who can reach the port can
change the grade. Run the server only on a trusted production network. On
Windows, the firewall may block the port when the server listens on
`0.0.0.0`. If it does, add a firewall rule that allows Python or port 8089.

On macOS, Syphon prints debug lines such as
`SYPHON DEBUG: SyphonServer: Server deallocing, name: (null)` when a stream
closes. They come from the framework's normal cleanup and need no action.

### Connect the grading software

In your grading software, add a LUT box at the hostname or address of the
computer running the server. Livegrade has no device type of its own for
this package. Choose the `PomfortVL for Unreal Engine` device instead,
which speaks the same protocol, and Livegrade lists the box with a `U`
badge beside it.

### Apply the LUT in a shader

The repository ships GLSL shaders that read a stream and apply the LUT
with tetrahedral interpolation. Tetrahedral interpolation blends the four
nearest LUT entries rather than the eight that trilinear uses, and holds
neutral grays more faithfully. Each shader detects the LUT size from the
texture, so it needs no configuration. They're short enough to fork for
another program.

| Program | Shader | Texture sharing | Setup |
| --- | --- | --- | --- |
| TouchDesigner | `client_integrations/td_hald_lut.glsl` | Spout or Syphon | [TouchDesigner guide](docs/guides/td-setup.md) |
| Pixera | `client_integrations/pixera_hald_lut.glsl` | Spout | [Pixera guide](docs/guides/pixera-setup.md) |

The shaders apply the full LUT to input values from 0 to 1, and clamp
anything brighter to the LUT's edge. A highlight brighter than 1 therefore takes
the transform of the LUT's white. That suits display-referred work, where
the LUT grades diffuse surfaces such as skin and scenery and bright
highlights should stay neutral: real-time rendering, and live events.

Scene-referred HDR, which spans many stops of exposure, needs more than
that. A shaper curve, such as log2 or PQ, would compress the range into 0
to 1 before the LUT and expand it afterwards, and the shaders don't
include one. If your workflow needs it, open an issue that describes the
workflow.

### Embed the server in Python

A Python program can run the server itself instead of launching the
command. The server still runs in its own process, so `start()` returns at
once:

```python
from virtual_gpu_lut_box import VirtualGPULUTBoxServer

server = VirtualGPULUTBoxServer(stream_name="OpenGradeIO-LUT")
server.start()

# The program keeps running while the server streams LUTs.

server.stop()
```

The constructor takes the same settings as the command line: `host`,
`port`, `stream_name`, `verbose`, and `info_logging`.

## Development

`uv sync` also installs the development tools. The project runs its tasks
through [Invoke](https://www.pyinvoke.org/), and
[docs/tasks.md](docs/tasks.md) describes each one. These are the ones you
need most:

```bash
uv run invoke quality   # format, lint, type check, spelling, security, banned patterns
uv run invoke test      # tests with coverage
uv run invoke build     # wheel and source distribution
uv run invoke all       # clean, then quality, test, and build
```

Run `uv run invoke --list` for the rest. CI runs `invoke quality` and
`invoke test` on Windows and macOS.

The shaders in `client_integrations/` are generated, and Git tracks the
output. Edit the sources in `client_integrations/src/` instead: the shared
interpolation code is in `hald_lut_core.glsl`, and each program has its own
template. Then build them again:

```bash
uv run python client_integrations/build_shaders.py
```

Add `--clean` to delete the generated shaders before the build.

## Contributing

Fork the repository and work on a branch. Add tests for your change, and
run `uv run invoke quality` and `uv run invoke test` before you open a pull
request.

## License

Copyright (c) 2025, [Fuse Technical Group](https://fuse-tg.com/).
Licensed under the [BSD 3-Clause License](./LICENSES/BSD-3-Clause.txt).

## Acknowledgments

- [Spout](https://spout.zeal.co/) for texture sharing on Windows.
- [Syphon](http://syphon.v002.info/) for texture sharing on macOS.
- [PyObjC](https://pyobjc.readthedocs.io/) for Metal on macOS.
- The OpenGL and GPU shader communities.
