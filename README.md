# ndicapi-sim

Synthetic NDI tracking data for offline development with
scikit-surgerynditracker. Generate moving tool poses and simulate visibility
changes without connecting a tracker or loading ROM files.

## Installation

```bash
python -m pip install ndicapi-sim
```

Using the simulator through scikit-surgerynditracker requires a tracker version
with simulator support. Until that support is released, check out the tracker's
simulator branch and install it from the tracker repository:

```bash
python -m pip install '.[simulator]'
```

Once a tracker release includes simulator support, you can install both with
`python -m pip install 'scikit-surgerynditracker[simulator]'`.

## Quick start

```python
from sksurgerynditracker.nditracker import NDITracker

tracker = NDITracker({
    "tracker type": "simulator",
    "romfiles": ["pointer.rom", "reference.rom"],
    "simulation": {"visibility interval": 0},
})
try:
    tracker.start_tracking()
    handles, timestamps, frames, poses, quality = tracker.get_frame()
    print(poses)
finally:
    tracker.close()
```

This creates two moving tools that remain visible. The ROM paths provide tool
names; the files do not need to exist. Poses use the tracker's usual matrix
format. Quaternion output and smoothing use the usual tracker settings.

To try an existing tracker configuration offline, change its tracker type:

```python
settings = dict(existing_settings)
settings["tracker type"] = "simulator"
tracker = NDITracker(settings)
```

## Configuration

Set simulation options in the `simulation` dictionary:

```python
"simulation": {
    "tool count": 3,
    "period": 8.0,
    "visibility interval": 0,
    "seed": 42,
}
```

| Option | Default | Description |
| --- | --- | --- |
| `tool count` | Number of `romfiles`, or `2` | Number of simulated tools, from 0 to 255. |
| `period` | `10.0` | Seconds per orbit. |
| `visibility interval` | `4.0` | Seconds between visible and missing states; `0` keeps tools visible. |
| `seed` | `None` | Integer seed for reproducible motion phases. |

Tools follow circular paths with changing orientation. Positions are in
millimetres. Without an explicit tool count, ROM paths determine the number and
names of tools; configurations without ROM paths produce two tools. An explicit
`tool count` overrides that default.

By default, tools alternate between visible and missing every four seconds.
Missing poses and quality values are reported as NaN by the tracker. Smoothing
can retain earlier visible samples; use a smoothing buffer of 1 when observing
visibility changes directly.

Motion advances with elapsed time. The simulator does not enforce a capture
rate, so poll at the rate your application needs. A seed reproduces motion
phases; matching samples also requires matching elapsed times.

Circular motion is currently the only supported mode. Recording playback is
not yet available. The simulator implements the ndicapi calls used by the
tracker's simulator mode; it does not emulate a physical device's full protocol.

## Development

From this repository:

```bash
python -m pip install -e '.[test,lint]'
python -m pytest -q
python -m pylint --reports=n --score=n ndicapi_sim tests
```

## License

MIT. See [LICENSE](LICENSE).
