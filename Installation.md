#Installation
The bots require python3 and a terminal or command prompt to operate.

##Mac OSX

###Homebrew

####Installing Homebrew
`ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

#####Installing python3 with Homebrew
`brew install python3`

####Installing / Running the bots
Once the httyd-bots-master.zip is extracted and the folder is placed in your desired directory,

`cd` to the httyd-bots-master folder

`sh install_all.sh`

Create a new folder for Cloudjumper (name it whatever you'd like). Copy `config.json` and `standard_modules` from the httyd-bots-master/cloudjumper 

Modify the config.json to your needs

`cd` to the new Cloudjumper folder

`python3 -m cloudjumper`
