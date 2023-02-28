_As of 2.32.0 this is no longer an issue._

If you have uninstalled or changed the installation directory from a previous version, you may need to manually delete the context menu.

To do so, follow these steps:

- Open the Command Prompt.
- Paste the following command if you're using Subsearch >= 2.31.0:
  - `reg delete HKEY_CURRENT_USER\Software\Classes\*\shell\Subsearch /f`
- Paste the following command if you're using Subsearch < 2.31.0:
  - `reg delete HKEY_CURRENT_USER\Software\Classes\*\shell\0.Subsearch /f`
- Press Enter.

~~Note: This issue will be fixed in a future update. I'm currently researching how to register a file type for a new application.~~ 
