Building DICE on Ubuntu 14.04

1. Install [Qt](http://www.qt.io/download-open-source/)
2. Build
  
  ```bash
$ sudo apt-get install -y git libssl-dev openssl libxt-dev cmake liblapack3 libgl1-mesa-dev build-essential
$ git clone https://github.com/diceproject/dice-dev.git dice && cd dice
$ mkdir thirdparty/Qt
$ cp -r ~/Qt/5.4/gcc_64/* thirdparty/Qt/
$ # unfinished
```

### Notes

- The build-scripts are great, but don't stop or inform you when things to wrong
- QWebEngine not supported with MinGW, this will make it more complicated getting the program built automatically as the only other option is VS2013 which isn't free and have more licensing issues for us to worry about. Not sure how it works with VS Express, will have a look. [Reference](https://bugreports.qt.io/browse/QTBUG-43349). Alternatively, can we compile it ourselves for MinGW?

