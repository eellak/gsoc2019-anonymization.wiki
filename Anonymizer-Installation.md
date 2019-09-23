## How to install the anonymizer package

### Prerequisites

* Python 3.6 or later
* pip3
### Installation

1. **Clone the repository**

    ```
    git clone https://github.com/eellak/gsoc2019-anonymization.git
    ```

2. **Install the requirments**

    ```
    cd gsoc2019-anonymization
    sudo pip3 install -r requirements_as_package.txt
    sudo apt-get install odt2txt
    ```

3. **Install the package**

    ```
    sudo -H python3.6 setup.py install
    ```  


4. **After a successful installation, the anonymization service can be imported in any python script just by adding** `import anonymizer`.