# Linux Hardware Monitor

A comprehensive Python-based system monitoring tool for Linux that provides real-time hardware metrics similar to hwinfo64. Features both text-based and graphical interfaces for monitoring CPU, GPU, memory, disk, and network usage.

## Features

### Real-time Monitoring
- **CPU Information**: Model name, core count, frequency, per-core usage, and temperature
- **GPU Support**: NVIDIA and AMD GPU detection with utilization, memory, temperature, and power draw
- **Memory Monitoring**: System RAM usage with detailed statistics
- **Disk I/O**: Filesystem usage, plus total data read/written and operation counts since boot
- **Network**: Upload/download bandwidth, total and per interface (physical interfaces only, so docker/bridge/VPN traffic isn't double counted)
- **Historical Data**: Rolling history of about 2 minutes in graph mode for CPU, memory, GPU, disk usage and network

### Display Modes
- **Standard Mode**: Detailed text-based display with color-coded usage bars
- **Graph Mode**: Real-time line graphs showing metric trends over time
- **Neofetch Mode**: System information display in neofetch-like format
- **CSV Recording**: Export metrics to CSV files for analysis

### Advanced GPU Detection
- **NVIDIA**: Full support via nvidia-smi with temperature, utilization, memory, and power
- **AMD**: Multi-layer detection system:
  - Vendor ID checking via `/sys/class/drm/card*/device/vendor`
  - lspci fallback detection
  - Reads utilization, VRAM usage, temperature, power, fan speed and core clock straight from the amdgpu driver's sysfs files, no extra tools needed
  - ROCm (`rocm-smi`) as a fallback for VRAM usage

## Installation

The recommended way to install is with [pipx](https://pipx.pypa.io/), which installs the tool from [PyPI](https://pypi.org/project/linux-hwinfo64/) into its own isolated environment and puts the `linux-hwinfo64` command on your `PATH`.

1. Install pipx if you don't have it:
   ```bash
   sudo apt install pipx        # Debian/Ubuntu
   sudo dnf install pipx        # Fedora
   sudo pacman -S python-pipx   # Arch
   pipx ensurepath              # add ~/.local/bin to PATH, then open a new shell
   ```
2. Install linux-hwinfo64:
   ```bash
   pipx install linux-hwinfo64
   ```
3. Run it:
   ```bash
   linux-hwinfo64
   ```

To upgrade or remove it later:
```bash
pipx upgrade linux-hwinfo64
pipx uninstall linux-hwinfo64
```

If you use [uv](https://docs.astral.sh/uv/), `uv tool install linux-hwinfo64` works the same way.

## Requirements

### Core Dependencies
- Python 3.10+ with psutil and distro

### GPU Support (Optional)
- **NVIDIA GPUs**: `nvidia-smi` command-line tool
- **AMD GPUs**: Nothing extra with the amdgpu driver. `rocm-smi` is only used as a fallback for VRAM usage

## Usage

### Running the Application
```bash
linux-hwinfo64                             # Standard monitoring mode
linux-hwinfo64 --graph                     # Graph mode with historical data
linux-hwinfo64 --neofetch                  # Display system info in neofetch-like format
linux-hwinfo64 --record                    # Record metrics to hw_metrics.csv
linux-hwinfo64 --record --output file.csv  # Record metrics to a custom CSV file
```

Press `q` to quit the monitor, or `Ctrl+C` to stop recording.

### CLI Arguments
- `--graph` or `-g`: Run in graph mode with historical charts
- `--neofetch` or `-n`: Display system information in neofetch-like format
- `--record` or `-r`: Record metrics to CSV file for analysis
- `--output` or `-o`: Specify output CSV filename used with `--record` (default: `hw_metrics.csv` in the current directory)
- `--help` or `-h`: Show all options and the log file location

### CSV Columns
`--record` writes about one row per second. GPU, disk and network columns are only included when that data is available when recording starts:

| Column | Meaning |
| --- | --- |
| `timestamp` | Local time of the sample |
| `cpu_usage` | Average CPU usage (%) |
| `mem_usage`, `mem_used_gb`, `mem_total_gb` | RAM usage (%), used and total (GB) |
| `gpu_util`, `gpu_mem_util`, `gpu_temp` | GPU utilization (%), memory utilization (%), temperature (°C). 0 if the GPU doesn't report a value |
| `disk_read_mb`, `disk_write_mb` | Total data read/written since boot (MB) |
| `disk_read_ops`, `disk_write_ops` | Total read/write operations since boot |
| `primary_disk_usage_pct` | Space used on the first listed filesystem (%) |
| `net_upload_mbps`, `net_download_mbps` | Network bandwidth in megabytes per second (MB/s), not megabits |

### Graph Mode Features
Real-time line graphs showing about 2 minutes of historical data:
- CPU usage trends
- Memory usage patterns
- GPU utilization history (if available)
- GPU memory usage trends (if available)
- Disk usage monitoring
- Network upload and download bandwidth (MB/s, auto-scaled)

![Screenshot of tool running in graph mode](https://raw.githubusercontent.com/MahmoudDolah/linux_hwinfo64/main/assets/graph-view.png)

![Screenshot of the tool running in the terminal](https://raw.githubusercontent.com/MahmoudDolah/linux_hwinfo64/main/assets/linux_hw_monitor_screenshot.png)

![Screenshot of the neofetch-style output](https://raw.githubusercontent.com/MahmoudDolah/linux_hwinfo64/main/assets/neofetch-view.png)

## Technical Implementation

### Architecture
- **SystemMonitor Class**: Core hardware detection and metrics collection
- **Caching System**: GPU type is detected once at startup, and the AMD utilization file lookup is cached for 60 seconds
- **Graceful Degradation**: Missing GPU tools don't crash the application
- **Multi-source Data**: Combines multiple system interfaces for comprehensive metrics

### GPU Detection Logic
1. **NVIDIA Detection**: Uses nvidia-smi for comprehensive metrics
2. **AMD Detection**: Multi-layered approach:
   - Primary: Vendor ID verification via sysfs
   - Secondary: lspci parsing for device identification
   - Metrics: amdgpu sysfs files (`mem_info_vram_*`, `gpu_busy_percent`, the card's `hwmon` sensors), rocm-smi fallback for VRAM

### Performance Features
- **Efficient Polling**: Refreshes roughly once per second (1-second wait plus the time to collect metrics)
- **Terminal Safety**: Automatic bounds checking, and the layout follows terminal resizes
- **Memory Efficient**: Rolling deque for historical data storage

## Development

### Running from Source
Clone the repository and run it with [uv](https://docs.astral.sh/uv/). `uv run main.py` takes the same arguments as the installed `linux-hwinfo64` command:
```bash
git clone https://github.com/MahmoudDolah/linux_hwinfo64.git
cd linux_hwinfo64
uv run main.py --graph
```

To try your local changes as an installed command, run `pipx install --editable .` from the checkout.

### Code Quality
```bash
uv sync                 # Install dependencies, including the dev group (ruff)
uv run ruff check .     # Lint code
uv run ruff format .    # Format code
```

### Releasing
CI (`.github/workflows/python-package.yml`) lints, smoke-tests and build-checks every push and PR to `main`. Publishing to PyPI is handled by `.github/workflows/python-publish.yml`:

1. Bump `version` in `pyproject.toml`, run `uv lock`, and merge both changes to `main` through a PR
2. Create a GitHub Release with a tag matching that version (e.g. `v0.3.0`)
3. The workflow checks the tag matches the version, builds the package and verifies it installs
4. Approve the `pypi` environment deployment when prompted, and the workflow uploads to PyPI via Trusted Publishing

### Logging
The application logs GPU detection issues and errors to `~/.local/state/linux-hwinfo64/hw_monitor.log` (or `$XDG_STATE_HOME/linux-hwinfo64/` if set) for debugging. `--help` shows the exact path.

## Compatibility Notes

### Multiple GPUs
Only one GPU is shown. NVIDIA is preferred if both vendors are present, and with several cards from the same vendor the first one detected is used.

### AMD GPU Support
AMD GPU metrics availability depends on your specific hardware and drivers:
- **Temperature**: Varies by card model and hwmon support
- **Memory Usage**: Read from `mem_info_vram_used`/`mem_info_vram_total`, falls back to ROCm tools if those aren't available
- **Power, Fan, Clock**: Read from the card's hwmon sensors, availability varies by card and kernel version
- **GPU Utilization**: May not be available on older cards/drivers

### System Requirements
- **Minimum Terminal**: 80x25 for standard mode, 100x35 for graph mode. Standard mode cuts off sections that don't fit and shows how many lines are hidden (around 50 rows shows everything on a 12-thread CPU). Graph mode skips graphs that don't fit, so all of them (including network) need about 50 rows without a GPU and 68 with both GPU graphs
- **Permissions**: Some GPU metrics may require elevated permissions
- **Dependencies**: Works with standard Linux utilities, enhanced with GPU tools

## Links
- [ROCm Installation Guide](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/quick-start.html)
- [NVIDIA Driver Installation](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)

