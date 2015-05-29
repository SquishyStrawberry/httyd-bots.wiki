#Installation
The bots require python3 and a terminal or command prompt to operate.

##Mac OSX

###Homebrew

####Installing Homebrew
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

####Installing Python 3 with Homebrew
`brew install python3`

#####Installing and Running the bots
Once the httyd-bots-master.zip is extracted and the folder is placed in your desired directory,

1. `cd <path to httyd-bots-master>`

2. `sh install_all.sh`

######Cloudjumper

1. Create a new folder for Cloudjumper (name it whatever you'd like). Copy `config.json` and `standard_modules` from httyd-bots-master/Cloudjumper 

2. Modify the config.json to your needs

3. `cd <path to new Cloudjumper folder>`

4. `python3 -m cloudjumper`

Cloudjumper should now be running. 

######Thornado

1. Create a new folder for Thornado (name it whatever you'd like). Copy `config.json` from httyd-bots-master/Thornado

2. Modify the config.json to your needs

3. `cd <path to new Thornado folder`Ω

4. `python3 -m thornado`

Thornado should now be running. 