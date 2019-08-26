## Installation

### Prerequisites
* Python 3.6 or later
* LibreOffice 6 or later

### Install the macros
A bash script named [setup_libreoffice_extension.sh](https://github.com/eellak/gsoc2019-anonymization/blob/master/libreoffice-extension/setup_libreoffice_extension.sh) is made to automate this process.

Run the script with `sudo` to install the extension.

```
cd libreoffice-extension
sudo ./setup_libreoffice_extension.sh
```

### Setup Reload Shorcut

Open libreoffice.

Go to **Tools** -> **Customize** -> **Keyboard** .

On the top right corner, select **LibreOffice**.

Type **Shift + F7**. Alternatively scroll down until you see the shortcut key **Shift + F7**. Select it.

In the search box under Functions type **Reload** (_Do not press enter otherwise the pop-up window will close_).

Wait until you see **Reload** under Function box and click on it.

Click on the button **Modify**.

Click **OK**.


***

### What does the script do 
In order all macros to be visible for libreoffice you should copy the _anonymizer_extension.py_ to the following path: _/usr/lib/libreoffice/share/Scripts/python/_ . In order to write to _/usr/...._ sudo access is required.

