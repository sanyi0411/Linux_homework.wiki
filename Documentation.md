# Documentation

This linux script clones a specific C++ repo from Github, builds the project, uploads the build information (whether it was successful or not) to a html file that can be view from anywhere on the world and send email notification to a list of email addresses.

## Prerequisites

- A version of Linux installed onto a machine or in VirtualBox
- Bash (shell)
- jq (json parser) and ssmtp (mailing)
- A github account
- C++ compiler (e.g. g++)
- Basic knowledge of the above

## How to use

1. Clone or download this repo
2. If you don't have the target repo cloned to your machine:
  * Place the build.sh and config.json files into an empty folder
  * The script will clone the target repo (and the repo needed for uploading the results) in this folder
3. If you already cloned the target repo:
  * Place the build.sh and config.json files next to your target repo (not inside!)
4. Make sure your Github username and password are configured otherwise the script will stop until you enter them at every run

### How to configure

To configure you don't need to edit the .sh file. All the necessary data is stored in a .json file. This makes it easier to read and maintain.

- Open the config.json file
- Under "git" specify the git repo you want to clone, the entry point (e.g. main.cpp) for you project and the branch you are working on
- Under "build" specify the compiler version you want to use
- Under "emails" list the email addresses where you want to send the notifications

### How to run

- To run the scripts once just add executive permission to the script
```
chmod +x ./build.sh
```
- You can now run it from the terminal

### How to run periodically

- To run periodically you can use `crontab`
```
sudo apt install cron
crontab -e
```

- In the opening file you can specify how often you want to run the script

- This will run the script at every hour:
```
0 * * * * ~/build.sh
```

- This will run the script at every midnight:
```
0 0 * * * ~/build.sh
```
- Running the builds at every midnight is favoured because at that time usually no one is in the office and the company servers have sufficient resources

## FAQ

### How to install jq
```
sudo apt install jq
```

### How to install ssmtp
```
sudo apt install ssmtp
```

### Where does it upload the results
- The place of this is hard coded into the script file, and cannot be altered from the config.json
- This is to make sure that nobody messes up the upload path and also this path ideally should not change once configured
- The place of this html is now in my repo so you will need "Collaborator access" if you want to upload your result here. Just message me if you want to, or alternatively you can give alter the script.
