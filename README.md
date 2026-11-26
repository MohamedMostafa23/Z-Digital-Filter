# Z Digital Filter

Explore how the position of a pole or zero changes a digital filter, then apply the design to an example ECG recording. The example below follows one filter from its pole-zero diagram to its frequency response and its output on 1,000 ECG samples.

I developed this filter-design tool in 2022 for the Digital Signal Processing course at Cairo University during my bachelor’s degree. Prof. Dr. Tamer Basha (Cairo University and Harvard Medical School) taught the course. I updated this README in November 2026 to make the project easier to explore. [Original 2022 code](https://github.com/MohamedMostafa23/Z-Digital-Filter/commit/9bcc7bee9e7e9f1baf86b809067d4b4fefe642c3)

## A filter that removes a constant offset

![A zero at 1 and a pole at 0.8 on the real axis. The corresponding magnitude response starts at zero and rises to about 1.11 at Nyquist.](docs/figures/pole-zero-response.png)

Place a **zero at 1** and a **pole at 0.8**. The resulting first-order filter has the transfer function

$$
H(z) = \frac{1 - z^{-1}}{1 - 0.8z^{-1}}.
$$

The zero cancels a constant input in steady state. The pole controls how quickly the filter settles after a change. Try moving the pole from `0.8` to `0.95`. The response to a step takes longer to decay, and the frequency range attenuated near DC becomes narrower.

## Run the example on the ECG recording

From the repository root, install the Python dependencies in a virtual environment.

```sh
python -m pip install flask pandas scipy requests
```

Run the following Python snippet from the same directory. It calls the Flask route directly and uses the filter shown above. The request loads the [example ECG CSV](https://github.com/MohamedMostafa23/Digital-Filter/blob/main/Data-Nor-ECG.csv) from GitHub, so it needs an internet connection.

```python
from app import app

points = [
    {"type": "nonConjZero", "point": [1.0, 0.0]},
    {"type": "nonConjPole", "point": [0.8, 0.0]},
]

with app.test_client() as client:
    response = client.post("/plot", json=points)
    assert response.status_code == 200
    data = response.get_json()

print("Samples:", len(data["data_Xaxis"]))
print("Original:", data["non_Filtered_Data"][:5])
print("Filtered magnitude:", data["Filtered_Data"][:5])
```

With the current recording, the first three input values are 1.13, 1.06 and 0.875. The corresponding filtered magnitudes are 1.13, 0.834 and 0.4822.

**Reading the output.** `data_Xaxis` contains the recording’s first column, and `non_Filtered_Data` contains its original samples. The backend returns the absolute value of each filtered sample in `Filtered_Data`. Negative deflections therefore appear positive. The figure above shows frequency-response gain, which is a different quantity from the sample magnitudes in the API response.

## Implementation

| Component | What it does |
| --- | --- |
| [Flask and SciPy backend](app.py) | Accepts real and imaginary pole-zero coordinates at `POST /plot`, converts them to filter coefficients with `scipy.signal.zpk2tf`, and applies `scipy.signal.lfilter` to the recording. |
| [Browser interface](templates/index.html) | Defines the pole-zero controls, magnitude and phase plots, all-pass controls, and original and filtered waveform views. |

The browser template references four project scripts (`Zplane.js`, `Ztransform.js`, `plot.js` and `data.js`) and a stylesheet that are absent from this checkout. The Python example exercises the filtering path independently of those browser assets.
