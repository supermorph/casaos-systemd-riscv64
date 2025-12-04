# CasaOS v0.4.15 - RISC-V 64-bit (systemd)

CasaOS package for RISC-V 64-bit architecture with systemd init system.

## Installation

### Debian Package Installation
```bash
sudo dpkg -i casaos-systemd-riscv64_*.deb
sudo apt-get install -f  # Fix dependencies if needed
```

### Manual Installation from Tarball
```bash
tar xzf casaos-systemd-riscv64-*.tar.gz
cd casaos-systemd-riscv64
sudo ./install.sh
```

## Architecture Information

- **Architecture**: RISC-V 64-bit (riscv64)
- **Init System**: systemd
- **Container Runtime**: Docker or Podman

## RISC-V Support

This package has been built and tested for RISC-V 64-bit platforms including:
- RISC-V development boards (StarFive VisionFive 2, etc.)
- RISC-V servers and workstations
- QEMU RISC-V virtual machines

## SQLite Database Driver

This build uses **mattn/go-sqlite3** (MIT License) instead of the default glebarez/sqlite driver, as the latter's dependency (modernc.org/libc) does not support RISC-V architecture.

See NOTICE file for full attribution.

## Requirements

- RISC-V 64-bit processor
- systemd init system
- Docker or Podman
- 1GB+ RAM recommended
- Network connectivity

## Source Code

Full source code with RISC-V modifications is available in the `source-code/` directory.

## Build Instructions

To build on RISC-V hardware:
```bash
cd source-code/
# Build each component
cd CasaOS && go build
cd ../CasaOS-Gateway && go build
# ... etc
```

## License

Apache License 2.0

This build also includes mattn/go-sqlite3 (MIT License).

See LICENSE and NOTICE files for complete licensing information.

## Support

- Official CasaOS: https://github.com/IceWhaleTech/CasaOS
- Report RISC-V specific issues: Create an issue in this repository
