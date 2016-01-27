# Scribe Setup in Unix

1. Install git:
  ```
  sudo apt-get update
  sudo apt-get install git
  ```

2. Install & start mongodb:
  ```
  sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
  echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
  sudo apt-get update
  sudo apt-get install -y mongodb-org
  sudo service mongodb start
  ```

3. Install RVM & Ruby:
  ```
  sudo apt-get install curl
  \curl -sSL https://get.rvm.io | bash
  source /home/`whoami`/.rvm/scripts/rvm
  rvm requirements
  rvm install 2.1.5
  rvm use 2.1.5 --default
  ```

4. Install Node:
  ```
  sudo apt-get install nodejs
  sudo apt-get install npm
  npm config set registry http://registry.npmjs.org/
  ```

5. Clone project:
  ```
  cd /my/projects/folder
  git clone https://github.com/zooniverse/scribeAPI.git
  cd scribeAPI
  ```

6. Setup gems and modules:
  ```bash
  gem install bundle # if you don't already have it
  bundle
  npm install
  ```

7. Setup your project (replace 'PROJECT_KEY' with the name of your project e.g. 'emigrant')

   `rake project:load['PROJECT_KEY']`

8. Run the server: `rails s`, and go to http://localhost:3000 in your browser

Next step: [[Creating Your Project]]