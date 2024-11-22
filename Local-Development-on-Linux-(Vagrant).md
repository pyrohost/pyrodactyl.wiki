# 🐧📦 Local Development on Linux (Vagrant)

## Prerequisites

Ensure you have the following installed:
- NodeJS (Latest LTS version)
- Git
- [Vagrant](https://www.vagrantup.com/)
- `libvirtd`
- `nfs-utils`

### Installing NFS Utils

1. **Fedora:**
   ```bash
   sudo dnf install nfs-utils
   ```

   **Ubuntu/Debian:**
   ```bash
   sudo apt-get install nfs-kernel-server
   ```

1. Enable and start the NFS server:
   ```bash
   # Start the service
   sudo systemctl start nfs-server

   # Enable on boot
   sudo systemctl enable nfs-server
   ```

## Development Setup

Follow these steps to set up your development environment:

1. Clone the Pyrodactyl panel repository
2. Install dependencies: `npm i`
3. Build the project: `npm run ship`
    - This caches build results and uploads sourcemaps to Sentry
    - Subsequent builds without code changes are nearly instant

> [!IMPORTANT]
> Files must be in `/var/www/pterodactyl` for `vagrant up` to work, unless specified otherwise in `Vagrantfile`

4. Run `vagrant up` to initialize the environment
    - Sets up wings and required services
    - Configures databases and applications
    - Takes approximately 15 minutes
5. Access Pyrodactyl at `localhost:3000` and login with the console-provided credentials
    - **⚠️ Important:** Use `localhost`, not `127.0.0.1`, to avoid CORS issues

### Troubleshooting

- **VM Configuration**: When using alternatives to `libvirtd`, modify the [Vagrantfile](https://github.com/pyrohost/pyrodactyl/blob/main/Vagrantfile) to allocate more than the default 512MB RAM

- **NFS Mount Error**: If you encounter a "Connection refused" error during first `vagrant up`, simply retry the command

- **Permission Issues**: Run commands with sudo: `sudo vagrant up`
