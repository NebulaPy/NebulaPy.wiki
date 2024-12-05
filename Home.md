Welcome to the NebulaPy wiki!

## Installation and setup on linux machine (debian/ubuntu)

+ clone https://github.com/arunmathewofficial/NebulaPy.git to your computer
+ pip install chiantipy, and other packages in NebulaPy/requirements.txt
+ download chianti database https://download.chiantidatabase.org/CHIANTI_10.1_database.tar.gz (1GB download)
+ unzip chianti database into a folder on your computer (5GB disk space needed)
+ add an environmental variable to your .bashrc : `export XUVTOP=$HOME/MY_CHIANTI_DIRECTORY` to point to where the chianti database is located.
+ install the python-silo interface using the script `install_silo.sh` in the NebulaPy root directory
+ correct bug in path to silo library in local distribution (add `/lib` to end of path in pypion file in path like `${HOME}/.local/venv/lib/python3.11/site-packages/pypion/SiloHeader_data.py`, line 18)
+ cd to NebulaPy
+ run `pip install .` to install 
+ run `install-database` from NebulaPy root directory to download all the stellar atmosphere SEDs (needs ~270MB).

Once everything is installed, go to `NebulaPy/problems` and run `python3 atlas_sed.py` after changing the paths in the python script to be appropriate for your chianti and nebulapy installations.  This should generate a lot of SED plots and some C++ source code in a text file that can be added to the PION source code for running simulations.  More info in [Make Atlas Binned SED](Make-Atlas-Binned-SED) on this task.


