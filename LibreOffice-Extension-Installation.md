## Installation

### Prerequisites
* Python 3.6 or later
* LibreOffice 6 

    Make sure that LibreOffice is installed via: `sudo apt-get install libreoffice` (**NOT** via `snap`).

    For help on installation you can check [this article](http://tipsonubuntu.com/2018/08/11/install-libreoffice-6-1-ubuntu-18-04-16-04/) on the paragraph `How to Install LibreOffice 6.1 via PPA in Ubuntu`

### Install the anonymizer package
Check the [installation guide](Anonymizer-Installation).

### Install the requirements
```
pip3 install -r requirements_libreoffice.txt
```

### Install the macros
A bash script named [setup_libreoffice_extension.sh](https://github.com/eellak/gsoc2019-anonymization/blob/master/libreoffice-extension/setup_libreoffice_extension.sh) is made to automate this process.

```
cd libreoffice-extension
sudo ./setup_libreoffice_extension.sh
```

### Setup Reload Shorcut

Open **LibreOffice**.

Go to **Tools** -> **Customize** -> **Keyboard** .

On the top right corner, select **LibreOffice**.

Type **Shift + F7**. Alternatively scroll down until you see the shortcut key **Shift + F7**. Select it.

In the search box under Functions type **Reload** (_Do not press enter otherwise the pop-up window will close_).

Wait until you see **Reload** under Function box and click on it.

Click on the button **Modify**.

Click **OK**.