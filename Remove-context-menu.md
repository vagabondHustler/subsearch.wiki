If you uninstall or change the installation directory from a previous version you might have to manually delete the context menu.

Start the Command Prompt and paste the following and then press Enter:

```reg delete HKEY_CURRENT_USER\Software\Classes\*\shell\Subsearch /f```