# sshmenu

A simple, interactive SSH menu that lets you quickly connect to your configured SSH hosts. No more typing hostnames or remembering server aliases!

## Features

- 📋 **Interactive menu** - Choose from your SSH hosts with arrow keys
- 🎨 **Multiple UI modes** - Uses `dialog`, `whiptail`, or fallback to simple text menu
- ⚡ **Auto-discovery** - Reads directly from your `~/.ssh/config`
- 🔧 **Easy installation** - Self-install with one command
- 🪶 **Lightweight** - Pure Bash script, no dependencies required

## Requirements

- Bash shell
- SSH client (`ssh`)
- **Optional**: `dialog` or `whiptail` for enhanced UI (automatically detected)

Install dialog for best experience:
```bash
# Fedora/RHEL/AlmaLinux
sudo dnf install dialog

# Debian/Ubuntu
sudo apt install dialog

# Arch Linux
sudo pacman -S dialog
```

## Installation

### Automatic Installation (Recommended)

Clone the repository and run the self-installer:

```bash
# Clone the repository (use your Git URL)
git clone <repository-url> sshmenu
cd sshmenu

# Run self-installer
./smenu --install

# Reload your shell configuration
source ~/.bashrc

# Done! Now you can use it anywhere
smenu
```

The installer will:
- ✓ Make the script executable
- ✓ Detect the script's location automatically
- ✓ Add an alias to your `~/.bashrc`
- ✓ Check for existing installations and offer to update

### Manual Installation

If you prefer manual installation:

```bash
# Clone the repository (use your Git URL)
git clone <repository-url> sshmenu
cd sshmenu

# Make executable
chmod +x smenu

# Add alias to your ~/.bashrc (replace /path/to/sshmenu with actual path)
echo 'alias smenu="/home/yourusername/dev/sshmenu/smenu"' >> ~/.bashrc

# Reload shell configuration
source ~/.bashrc
```

### Alternative: Add to PATH

Instead of an alias, you can add the script to a directory in your PATH:

```bash
# Create personal bin directory if it doesn't exist
mkdir -p ~/.local/bin

# Copy or symlink the script
cp smenu ~/.local/bin/smenu
# OR
ln -s "$(pwd)/smenu" ~/.local/bin/smenu

# Make sure ~/.local/bin is in your PATH (add to ~/.bashrc if needed)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Usage

Simply run:
```bash
smenu
```

The menu will display all SSH hosts from your `~/.ssh/config` file. Use:
- **Arrow keys** (with dialog/whiptail) or **number keys** (simple mode) to select a host
- **Enter** to connect
- **ESC** or **Cancel** to exit

### Command-Line Options

```bash
smenu [OPTIONS]

OPTIONS:
    --install       Install smenu by adding an alias to ~/.bashrc
    --uninstall     Remove smenu alias from ~/.bashrc
    --help, -h      Show help message
    --version, -v   Show version information
```

**Examples:**
```bash
smenu              # Launch interactive menu
smenu --install    # Install as shell alias
smenu --uninstall  # Remove shell alias
smenu --help       # Show help
smenu --version    # Show version
```

### Example SSH Config

Make sure you have hosts configured in `~/.ssh/config`:

```ssh-config
Host production-server
    HostName prod.example.com
    User admin
    Port 2222

Host dev-server
    HostName dev.example.com
    User developer

Host database
    HostName db.internal.example.com
    User dbadmin
    IdentityFile ~/.ssh/db_key
```

The menu will show: `production-server`, `dev-server`, and `database`.

## Configuration

The script automatically:
- Reads from `~/.ssh/config`
- Ignores wildcard hosts (`Host *`)
- Detects and uses the best available menu tool

No additional configuration needed!

## Troubleshooting

### "No SSH hosts found in ~/.ssh/config"

- Make sure you have a `~/.ssh/config` file
- Check that it contains `Host` entries (not just `Host *`)
- Verify file permissions: `chmod 644 ~/.ssh/config`

### Menu looks ugly or doesn't work

- Install `dialog` for the best experience: `sudo dnf install dialog`
- The script automatically falls back to `whiptail` or simple text menu

### Alias not working after installation

- Make sure you reloaded your shell: `source ~/.bashrc`
- Or open a new terminal window
- Check if the alias exists: `alias | grep smenu`

### Script not executable

```bash
chmod +x /path/to/smenu
```

## Uninstallation

### Automatic Uninstallation (Recommended)

```bash
smenu --uninstall
source ~/.bashrc
```

### Manual Uninstallation

If you prefer to remove manually:

```bash
# Remove alias from ~/.bashrc
sed -i '/alias smenu=/d' ~/.bashrc
sed -i '/# SSH Menu/d' ~/.bashrc

# Reload shell
source ~/.bashrc
```

### Complete Removal

To remove the repository entirely:

```bash
# Uninstall alias first
smenu --uninstall
source ~/.bashrc

# Remove repository
rm -rf /path/to/sshmenu
```

## License

This project is licensed under the GNU General Public License v3.0 or later - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## Author

Developed with ❤️ for sysadmins who manage too many servers
