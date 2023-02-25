If you uninstall or change the installation directory from a previous version you might have to manually delete the context menu.

Start the Command Prompt and paste the following and then press Enter:

- ```reg delete HKEY_CURRENT_USER\Software\Classes\*\shell\Subsearch /f```

---

PS This is gonna be fixed in the future, just have to find some time to read up on how to register a file type for a new application, have done this manually with a read/write module, see [read and write registry](https://github.com/vagabondHustler/subsearch/blob/main/src/subsearch/utils/raw_registry.py).