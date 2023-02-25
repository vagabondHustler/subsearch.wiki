Every release has a attached virustotal analysis of the compiled code for transparency reasons.

There are a few false positives, like `Trojan.PSW.Python.iv`, `Trojan.Stealer.Win32.29558`, `Trojan.Win32.Save.a`, `Trojan.Generic.hhkmb` etc.

I have done my best to remove them, but there will probably always be false positives for as long as I don't have a code signature (which would cost money I'm not willing to spend at the moment)

If you are unsure if they really are false positives (which you should be), the source code is always available here on github to be read.
If you want to compile the code yourself, all the information you need to pass into cx_Freeze can be found in the [setup.py](https://github.com/vagabondHustler/subsearch/blob/main/setup.py), [pyproject.toml](https://github.com/vagabondHustler/subsearch/blob/main/pyproject.toml) files and the workflow file [release.yml](https://github.com/vagabondHustler/subsearch/blob/main/.github/workflows/release.yml) under job `build-and-publish` name `Build executable`.

Also see [README - Source](https://github.com/vagabondHustler/subsearch#src), and the offical [cx_Freeze documentation](https://cx-freeze.readthedocs.io/en/latest/setup_script.html)