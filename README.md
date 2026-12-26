# similaritymeasures-blood: a port of the Python library similaritymeasures in Blood

similaritymeasures-blood is an independent port of part of the Python library [similaritymeasures](https://github.com/cjekel/similarity_measures) 1.5.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: measuring how alike two curves are. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`frechet_dist`, `dtw`, `dtw_path`, `area_between_two_curves`, `curve_length_measure` and `pcm`

**Limits:** `dtw` knows the metrics euclidean, cityblock, chebyshev and sqeuclidean. No NaN or infinity. The three curve functions need float64 arrays. Results may differ in the last digits (1e-9). The original already uses compiled NumPy and SciPy for some steps.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later, with NumPy. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/similaritymeasures-blood.git
cd similaritymeasures-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("similaritymeasures")
```

## Tests

3 tests in Blood, and 412 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Frechet distance of two curves with 200 points | 36.4 | 0.317 | 115 times faster |
| Area between curves with 200 and 100 points | 25.5 | 0.0532 | 479 times faster |
| Partial curve mapping, 200 points | 6.08 | 0.931 | 6.5 times faster |
| Frechet distance of two curves with 5 points | 0.0286 | 0.0125 | 2.3 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can similaritymeasures-blood replace the Python library similaritymeasures?

Only for the part it covers: `frechet_dist`, `dtw`, `dtw_path`, `area_between_two_curves`, `curve_length_measure` and `pcm`. `dtw` knows the metrics euclidean, cityblock, chebyshev and sqeuclidean. No NaN or infinity. The three curve functions need float64 arrays. Results may differ in the last digits (1e-9). The original already uses compiled NumPy and SciPy for some steps. For input it does not cover it stops with an error. You build it yourself, and importing similaritymeasures still loads the original.

### Is similaritymeasures-blood faster than similaritymeasures?

In the main task (Frechet distance of two curves with 200 points) this project measured 36.4 ms for the original and 0.317 ms for the Blood version, which is 115 times faster. No measured task was slower.

### Does similaritymeasures-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
