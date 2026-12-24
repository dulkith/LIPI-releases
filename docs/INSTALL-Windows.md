# Install LIPI on Windows

A Windows installer/package is not published in the public releases repo yet.

## Build from source
1. Install **Rust** (rustup) and Visual Studio C++ Build Tools.
2. Clone the repo:
   ```bash
   git clone https://github.com/dulkith/LIPI.git
   cd LIPI
   ```
3. Build:
   ```bash
   cargo build --release
   ```
4. Run `target\release\lipi.exe`.

## Notes
- If Windows SmartScreen warns, choose **More info → Run anyway** only for trusted builds.
- Source repo: https://github.com/dulkith/LIPI
