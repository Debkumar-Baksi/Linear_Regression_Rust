# Guide

## How the Code Works

The project is split into a Rust training module and a Python prediction script. The Rust program ingests data from a CSV file, computes the ordinary least squares linear regression parameters, and outputs those parameters to a serialized JSON file. The Python script then reads that JSON file to perform inference on new inputs.

## Main Modules and Functions

### Rust (`linreg_rust/src/main.rs`)

- `Model`: A struct deriving `Serialize` and `Deserialize` containing two `f64` fields:
  - `slope`
  - `intercept`
- `read_csv(path: &str) -> Result<(Vec<f64>, Vec<f64>), Box<dyn Error>>`: Opens a CSV reader from the provided file path, iterates through records, and parses the columns into vectors of `f64` representing independent variables (`xs`) and dependent variables (`ys`).
- `linear_regression(xs: &[f64], ys: &[f64]) -> (f64, f64)`: Computes the simple linear regression slope and intercept using least squares formulas over slices of data.
- `main() -> Result<(), Box<dyn Error>>`: Coordinates reading the dataset, training the model, serializing the resulting parameters, and writing them to `model.json`.

### Python (`predict.py`)

- Loads `linreg_rust/model.json` using the standard `json` library.
- Extracts the `slope` and `intercept` values.
- `predict(area)`: Computes and returns the estimated price using the linear equation `slope * area + intercept`.
- Handles user input from the console to calculate a predicted price for a given area value, handling parsing errors if invalid input is provided.

## Configuration

- `Cargo.toml`: Configures the Rust package name, edition (2021), and external dependencies (`csv = "1.3"`, `serde = { version = "1.0", features = ["derive"] }`, and `serde_json = "1.0"`).

## Inputs and Outputs

### Inputs
- `housing.csv`: Located in the root project folder, containing comma-separated rows of `area` and `price` values.
- Console input: A numeric value representing the area provided when executing `predict.py`.

### Outputs
- `model.json`: Generated inside the `linreg_rust` directory by the Rust program, storing the computed `slope` and `intercept` in JSON format.
- Console output: Training logs from Rust and prediction results from Python.
