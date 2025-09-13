# Reflection

Since I already had some experience with framework installation and environment setup, I did not run into any significant issues during the setup process. The majority of the procedures, including installing Django, setting up a virtual environment, verifying the Python version, and operating the server, went without any problems. For me, the process was simpler and easier because of this prior knowledge.

I did observe a minor problem, though, with the location of the `activate.ps1` script for my virtual environment. As is typical for Unix-based systems, the script was first created inside the `bin` folder. I thought it would be located in the `Scripts` directory on Windows.  Although this was not technically a problem since the environment still worked, I preferred following the Windows convention for better consistency.

To resolve this, I used the **py launcher** instead of calling Python directly. By running the command `py -m venv .venv` instead of `python -m venv .venv`, the virtual environment was created with the `Scripts` folder as expected. This small adjustment made the setup feel more natural on Windows, and everything else worked perfectly afterward.
