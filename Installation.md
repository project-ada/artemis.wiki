apt-get install build-essential libxml2-dev libxslt1-dev zlib1g-dev

git clone git@github.com:project-ada/artemis.git

cd artemis

virtualenv .

source bin/activate

pip install -r requirements.txt

vim config.yml