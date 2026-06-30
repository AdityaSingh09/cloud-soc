# Access Control and File System Permissions

## 1. Administrative Isolation
Strict logical segregation exists between the administrative account (`adi`) and the honeypot root simulation account (`root`). Administrative SSH access is locked to port `2223`, while attack traffic is constrained within the container layer on port `2224`.

## 2. Technical Deviation: Directory Permission Hardening
During deployment, standard Docker mount policies resulted in a `PermissionError (Errno 13)` when the unprivileged container process (UID 1000) attempted to dynamically provision runtime files.
* **Resolution:** Directory trees under `cowrie-data/var/lib/cowrie/` and `cowrie-data/var/log/cowrie/` were modified to a wide read/write structure (`777` / `chown 1000:1000`).
* **Justification:** This structural allowance was verified as safe because the volume mount is entirely localized to an isolated sandbox project space (`~/cloud-soc/cowrie-data/`) and does not impact the host OS root directory.