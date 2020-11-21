### Setup Virtual Env for Windows
* Navigate to "~/backend" Django folder
* If the "venv" folder does not exist, create it with `python -m venv \venv`
* Activate the Python virtual environment with `\venv\Scripts\activate.bat`

Windows CMD is recommended. Other terminals may not correctly run Python commands in Windows.  
Instructions Based on: [Tech Coil Tutorial](https://www.techcoil.com/blog/how-to-create-a-python-3-virtual-environment-in-windows-10/)

### Setup Virtual Env for macOS
* Navigate to "~/backend" Django folder
* Create a virtual environment "venv" with `virtualenv --python=python3 venv`
* Activate the Python virtual environment with `source venv/bin/activate`

`pip install -r requirements.txt`