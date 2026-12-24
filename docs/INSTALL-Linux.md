# Install LIPI on Linux

A Linux package is not published in the public releases repo yet.

## Build from source
1. Install Rust (rustup) and required build dependencies for your distro.
2. Clone the repo:
   ```bash
   git clone https://github.com/dulkith/LIPI.git
   cd LIPI
   ```
3. Build:
   ```bash
   cargo build --release
   ```
4. Run the app.

## Notes
- Linux input permissions/setup can vary by distro and desktop environment (X11/Wayland).
- If typing doesn’t work, run from terminal to check logs and verify permissions.
- Source repo: https://github.com/dulkith/LIPI
