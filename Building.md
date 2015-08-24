Building DICE on Ubuntu 14.04

1. Install [Qt](http://www.qt.io/download-open-source/)
2. Build
  
  ```bash
$ sudo apt-get install -y git libssl-dev openssl libxt-dev cmake liblapack3 libgl1-mesa-dev build-essential
$ git clone https://github.com/diceproject/dice-dev.git dice && cd dice
$ mkdir thirdparty/Qt
$ cp -r ~/Qt/5.4/gcc_64/* thirdparty/Qt/
```
