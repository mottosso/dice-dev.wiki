Build on Ubuntu 14.04

1. Install [Qt](http://www.qt.io/download-open-source/)
2. Build
  
  ```bash
$ sudo apt-get install -y git libssl-dev openssl libxt-dev cmake liblapack3 libgl1-mesa-dev build-essential
$ git clone https://github.com/diceproject/dice-dev.git dice && cd dice
$ mkdir thirdparty/Qt
$ cp -r ~/Qt/5.4/gcc_64/* thirdparty/Qt/
```

Notes:

- The build-scripts are great, but don't stop or inform you when things to wrong
- QWebEngine not supported with MinGW, this will make it more complicated getting the program built automatically as the only other option is VS2013 which isn't free and have more licensing issues for us to worry about. Not sure how it works with VS Express, will have a look. [Reference](https://bugreports.qt.io/browse/QTBUG-43349). Alternatively, can we compile it ourselves for MinGW?

### First Impressions

1. When launching the app, the output in the console is a little scary, primarily the warnings from QFont. `
QFont::setPointSizeF: Point size <= 0 (0.000000), must be greater than 0`
2. The folder-like structure to the side looks like things already in my project, but really they are templates for things I can add
3. When clicking STL Import, nothing happens, I expected it to appear on the canvas
4. When dragging it to the canvas, I didn't know what was expected of me
5. Double clicking on it made my canvas go away with no obvious indication of where it went or how I can get back.
6. I got back by clicking Home and then Desk again.
7. Couldn't find a save button
8. Upon opening again, I can see that my project was saved.

### Overall First Impression

Initially I wasn't sure what to do. I think this may be because I didn't have a goal in mind prior to opening the interface, and what I wasn't quite sure what the program could do to begin with.

I think those are two things that needs to happen first before anyone attempts to use it.

For a goal, a tutorial might help. Something for the user to accomplish. The tutorial could also illustrate what the program could actually do. Like solve for some simulation in some practica problem, not just in the aerospace sector, but for anyone (if it truly is for anyone).

On that note, from speaking with you on Gitter, it sounds as though the scope of the project is quite large. I think it could benefit both us developing but also your users if there were some fixed boundaries as to what the program is meant for. It's easy to expand from there later on, but much more difficult to contract once more people start coming on board making feature request.

