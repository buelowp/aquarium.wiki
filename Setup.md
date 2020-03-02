# Getting the program setup

## Building it

Note that building this on a Pi Zero W is slow, my builds take 10+ minutes to complete, but you really only do this once, so it is what it is.

```
git clone https://github.com/buelowp/aquarium.git
cd aquarium
mkdir build
cd build
cmake ..
make
sudo cp app/aquarium /usr/bin
```

Set it to start using rc.local
```
sudo echo '/usr/bin/aquarium' >> /etc/rc.local
```

Set the configuration so it starts as expected
```
sudo mkdir -p /root/.config
cd aquarium
sudo cp aquarium.config /root/.config
```
