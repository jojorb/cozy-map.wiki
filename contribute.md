# How to contribute


## update the wiki
should fork the wiki repository to update it and submit your change with a pull request on the wiki branch.

## sharing user experience
by sharing ideas or feedback on the forum or IRC is awesome!
come to the cozy meetup, and meet irl.

## clone and start the app locally
At this time the project is in active development so just keep in touch with me on IRC cozy.
To test the app without knowledge on your computer follow this step:

#### get your tools
make sure you have the right minimum tool already installed.

```
sudo apt-get install git

wget https://nodejs.org/dist/v4.4.2/node-v4.4.2.tar.gz
tar -xvzf node-v4.4.2.tar.gz
cd node-v4.4.2
./configure
make
sudo make install
```

```
node -v
npm -v
```

Map is a client App so there is no server deploy with it.  

**option 1 fast stand alone testing:**  
with a lightweight node server like with `http-server` *a simple zero-configuration command-line http server*. You will be able to serve any repository you like.

`npm install http-server -g`


**option 2 full cozy testing:**  
...

--

#### Clone the repository:
go to the directory where you want to put the cozy-map folder

```shell
cd ~/project/
git clone git://git@github.com/RobyRemzy/cozy-map.git && cd cozy-map
npm install
```

**Start the server:**  

**Option 1:**

```shell
cd ~/project/cozy-map
http-server -p9099 -o --cors
```

It will open your browser or a tab with cozy-map.  
if you mod some JavaScript code you need to update the build by doing:  

```
cd ~/project/cozy-map
npm run build
```

**Option 2:**  

```shell
cd ~/project/cozy-map
npm run build

...

```

## mod the source

You should always keep the master branch updated enter the cli under every time you want to dev you checkup.

```shell
cd ~/project/cozy-map
git pull
```

and dev inside the developer branch

```shell
cd ~/project/cozy-map
git checkout developer
```

run the build

```
cd ~/project/cozy-map
npm run build
npm run build-min
```

serve and update you app

```shell
npm run start
```
and

```shell
http-server -p9099 -o --cors
```


## Doing a Pull Request on GitHub

If you mod inside the master branch you should first do a pull request to your `developer` branch. A pull request should be done on the developer branch.  

You did some modification and want to share it for a pull request:  
first check the correct form rules of coding by doing  

```shell
cd ~/project/cozy-map
npm run lint
```

If you have installed the `eslint` package globally you can auto correct all basic mistakes in CLI

```shell
npm install -g eslint eslint-config-mourner
```

example to lint the app.js file

```shell
cd ~/project/cozy-map
eslint --fix src/app.js
```
