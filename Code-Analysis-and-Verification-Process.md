To maintain transparency, each non pre-release of Subsearch includes a VirusTotal analysis of the compiled code. 

False positives have been identified in the past, such as `Trojan.PSW.Python.iv`, `Trojan.Stealer.Win32.29558`, T`rojan.Win32.Save.a`, and `Trojan.Generic.hhkmb`. While efforts have been made to remove these false positives, they may still be present due to the lack of a code signature.


If you are unsure whether these are false positives, you can review the source code on Github. If you wish to compile the code yourself, refer to the [setup.py](https://github.com/vagabondHustler/subsearch/blob/main/setup.py), [pyproject.toml](https://github.com/vagabondHustler/subsearch/blob/main/pyproject.toml), and [release.yml](https://github.com/vagabondHustler/subsearch/blob/main/.github/workflows/release.yml) files in the Subsearch repository. 

For more information, refer to the README - [Source](https://github.com/vagabondHustler/subsearch#src) section of the Subsearch Github repository and the official cx_Freeze [documentation](https://cx-freeze.readthedocs.io/en/latest/setup_script.html).
