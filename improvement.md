* [New ideas](https://github.com/RobyRemzy/cozy-map/wiki/improvement#new-ideas)
* [How to contribute](https://github.com/RobyRemzy/cozy-map/wiki/improvement#how-to-contribute)


***


# New ideas

There are probably some bunch of Konnectors ideas around that App, let us know which one you would like here or there: [Cozy Forum](https://forum.cozy.io/).

some idea could be already **in App** or could be **planned**. It mean that there is aleary a small proof of concept, like a git file or any simple source already render somewhere. Some other are **not planned** it mean that it could be done with some adjustments.

How To Help?  
If you have a request or an idea you can submit it [here](https://github.com/RobyRemzy/cozy-map/issues/16) or better you can build a proof of concept with a sample and submit [here too](https://github.com/RobyRemzy/cozy-map/issues/16).

### sample

How to create or use the sample? Download or fork that [Git](https://gist.github.com/RobyRemzy/803d0d4bed379633d760c64f860e1d14) drop it into a new folder. If you don't have a server installed just do `npm install http-server -g` open a terminal go to the new folder with the index.html and do `http-server -p9099 -o --cors`. Edit your file.

## Konnector or Cozy-App

quick list

### in App

- [x] fetch OSM data
- [x] contribute to OSM (by link but not in app yet)
- [x] fetch open weather stations
- [x] fetch highlight earthquake activity
- [x] fetch highlight volcanic activity (need a specific layer)

### planned

- [x] update HasteBin to fetch file to be used by Map (.yaml, .geojson .gpx ect...)
- [x] [render contact on map](http://bl.ocks.org/RobyRemzy/27c88727054f1869e8c88bd721ff09b0)


### not planned

- [ ] filled-up some lat, lng slugs for Cozy-contact
- [ ] geo-location during an address filled-up inside Cozy-contact with a minimap `div`
- [ ] render Cozy-contacts on map (layer by tags or all)
- [ ] render photo on map
- [ ] render a minimap for calendar event and/or alert with an address
- [ ] render on map all the past events from calendar with an address

- [ ] upate Twitter konnector to display tweets on map. [Twitter Konnector](https://github.com/cozy-labs/konnectors/blob/master/server/konnectors/twitter.coffee)
- [ ] Facebook konnector to display places checked in or been.

- [ ] update Kyou to fetch the geodata files from iot

- [ ] update Cozy-Files to use stored geo-files (geojson, json, gpx, cvs, .kml ect...)
- [ ] render a minimap (like flickr) for Cozy-image (image with geodata)

- [ ] show habits from Kresus to Map

- [ ] use Map search point/route to provide cost estimation for services

- [ ] contribute to Mapillary

- [ ] fetch airplane radar



# How to contribute

## clone and start the app locally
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

please do a pull request on `developer` branch.

check the lint.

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

