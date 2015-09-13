
## Requirements ##
- node & npm - [installer](https://nodejs.org/en/)
- gulp - `sudo npm install -g gulp`
- .jshintrc - [file](http://sebastiandahlgren.se/2014/05/23/javascript-linting-in-atom/)

## Getting Started ##
1. Clone the repo:

    ```bash
    git clone git@github.com:podtogether/pod-test-prototype.git
    ```
2. Install packages:

    ```bash
    npm install
    ```
    
3. Run gulp:

    ```
    # If you need to, you might have to build first.
    gulp build

    # Then proceed using gulp in most situations.
    gulp
    ```


## Gulp Overview ##

- Lint JavaScript. (Seriously. Do it.)
- Compile Sass files. (Browsers can’t read that stuff...)
- Concatenate JavaScript. (Reduce HTTP Requests!)
- Minify and rename said concatenated files. (Every little bit counts!)

`gulpfile.js` contains the gulp task configuration where tasks are defined to 
be run.