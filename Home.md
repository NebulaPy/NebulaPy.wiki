Welcome to the NebulaPy wiki!

## Installation and setup on linux machine (debian/ubuntu)

```bash
# This will also install dependencies
pip install NebulaPy

# Download and set up the CHIANTI database (require ~1 GB disk space)
wget https://download.chiantidatabase.org/CHIANTI_10.1_database.tar.gz

# Extract it to a directory (~5 GB disk space required)
tar -xzf CHIANTI_10.1_database.tar.gz -C CHIANTI-DATABASE-DIRECTORY

# Add the following environmental variable to your .bashrc
echo "export XUVTOP=CHIANTI-DATABASE-DIRECTORY" >> ~/.bashrc

# Reload your .bashrc
source ~/.bashrc

# Install the Python-SILO interface:
# Execute the following command from the NebulaPy root directory.
install-silo

# Fix the SILO library path in your local distribution:
# Open the file:
#   ${HOME}/.local/venv/lib/python3.11/site-packages/pypion/SiloHeader_data.py
# Modify line 18 to append /lib to the path

# To download the NebulaPy database:
# Execute the following command from the NebulaPy root directory.
# If a destination path is not specified, the download will default to the
# root directory. This requires approximately 270 MB of additional space.
download-database [destination_path]

# Add environmental variable for NebulaPy Database
echo "export NEBULAPYDB=NEBULAPY-DATABASE-DIRECTORY" >> ~/.bashrc

# Reload your .bashrc
source ~/.bashrc

Once everything is installed, go to `[NebulaPy GitHub](https://github.com/arunmathewofficial/NebulaPy)/problems/SEDs` and run `python3 atlas_sed.py` after changing the paths in the python script to be appropriate for your chianti and nebulapy installations.  This should generate a lot of SED plots and some C++ source code in a text file that can be added to the PION source code for running simulations.  More info in [Make Atlas Binned SED](Make-Atlas-Binned-SED) on this task.


