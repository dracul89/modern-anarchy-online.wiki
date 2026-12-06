The client keeps its settings and logs in one folder per computer:

| System | Folder |
|---|---|
| Windows | `%APPDATA%\ModernAnarchyOnline` |
| Linux and macOS | `$XDG_CONFIG_HOME/ModernAnarchyOnline`, else `~/.config/ModernAnarchyOnline` |

The launcher's **SETTINGS**, **Files** page, lists the folders with an **Open** button for each.

| What | Where |
|---|---|
| Settings | `mao.ini` |
| Crash log | `crash.log` |
| Screenshots (F12) | `screenshots/` |
| Chat logs | `chat/` |
| Automatic backups of the settings | listed under "The automatic backups" on the Files page |

## Moving or sharing the settings

- **Move to a folder...** on the Files page puts the windows, bars, keys, chat windows and options in a folder of
  your choosing, such as one a cloud drive keeps, so that every computer using it has the same. Each computer keeps
  its own display, graphics device and game folder.
- **Back up...** saves the settings as one `.zip` file; **Restore...** puts one back.
- **Import** brings your preferences over from the original client.
- To run with a settings file elsewhere, set `MAO_SETTINGS` to its path, or put a `mao.ini` in the folder the client
  is started from.
