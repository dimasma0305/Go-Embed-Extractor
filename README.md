# Go-Embed-Extractor

This repository contains a Python script to extract files embedded in Go binaries using the `embed` package.

## Usage

You can use the `extract_embed.py` script to extract embedded files from a Go binary.

### Prerequisites

- Python 3
- `pyelftools` library

You can install the required library using pip:

```bash
pip install pyelftools
```

### Running the Script

Run the script by providing the path to the Go binary as an argument:

```bash
python3 extract_embed.py <binary_path> [optional_hex_addr]
```

- `<binary_path>`: Path to the compiled Go binary.
- `[optional_hex_addr]`: (Optional) The virtual address of the `embed.FS` variable. If not provided, the script attempts to auto-detect it.

### Example

```bash
python3 extract_embed.py ./my_go_app
```

The extracted files will be saved in the `extracted_embed` directory.
