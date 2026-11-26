# FileX for TOS 7

FileX provides a web file manager for a dedicated directory on your NAS. This package uses upstream FileX 0.61.3 on x86_64 and aarch64.

Open FileX from App Center or visit `http://NAS:19152/admin`. The first launch creates a local administrator and places the temporary password in the protected `/data/.first-run.txt` file inside the container. An authorized NAS administrator can read the initial credentials in Docker Manager. Change the password after the first sign-in, then use `/drive` for everyday file management. Keep the application on a trusted network or put it behind a TLS proxy.

The packaged storage is local and writable. In Docker Manager, use the mount for `/srv/files` to identify the directory exposed through FileX. The separate `/data` mount holds account settings, the SQLite database, indexes and cache. The first-time initializer prepares only these two application directories. FileX runs as UID and GID 1000. Back up both mounts before uninstalling or replacing the application, and review who has access to files and sharing links.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/BRF-Tech/filex)
