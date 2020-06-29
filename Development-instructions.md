_These are instructions to follow for building, running, and deploying our application as well solving frequently occuring problems. Will be later fixed._

# 1. Deployment
## 1.1. Dash Apps on Google Cloud App Engine
_The dash application can be deployed as follows:_
1. Connect to the App Engine via the Google Cloud Shell or the terminal
2. Clone the repository from git: $ git clone https://github.com/Fleet-Analytics-Dashboard/Application.git (maybe delete older version before)
3. Navigate into the folder $ cd Application
4. Install dependencies: $ pip3 install -r requirements.txt --user (resource: [How to use requirements.txt to install all dependencies in a python project](https://stackoverflow.com/questions/41457612/how-to-use-requirements-txt-to-install-all-dependencies-in-a-python-project)
5. Deploy application: $ gcloud app deploy (app is the name of the file that includes entrypoint of the app, in this case app.py)

## 1.2. Dash Apps on Google Cloud Compute Engine
Installing virtualenv and python (https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)
sudo apt install python3.7 python3-dev python3-venv python3-pip libffi-dev libssl-dev git

Cloning git repository
git clone -b 56-connect-application-with-database https://github.com/Fleet-Analytics-Dashboard/Application.git

Going into Application folder
cd Application

Creating a virtual environment
python3 -m venv env

Activating a virtual environment
source env/bin/activate

Install dependencies
pip3 install -r requirements.txt

Installing libpq-dev for fixing "pg_config executable not found"
sudo apt-get install libpq-dev

Installing wheel for installing Dash "Failed building wheel" (https://stackoverflow.com/questions/53204916/what-is-the-meaning-of-failed-building-wheel-for-x-in-pip-install)
pip3 install wheel

Access
http://34.107.70.0:8080/

# 2. Dash app run issue "address already in use"
Changing branches may lead to address already in use issue. After changing a branch, a local Python application does not terminate the previous application. Therefore, it must be terminated (OSError: [Errno 48] Address already in use). The solution is as follows

1. Open a terminal
2. ps -fA | grep python (lists all running Python applications with its respective number)
3. kill <numberOfRunningApplication> (kills the respective application)
4. Now the app can again run on the local standard port (it was freed up) 