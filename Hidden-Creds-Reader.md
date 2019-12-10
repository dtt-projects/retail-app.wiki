This file is meant to read the hidden creds file which keeps confidential information off of Github. [Here](https://github.com/dtt-projects/retail-app/blob/master/scripts/read-hidden.js) is a link to the file. Below is the code that was used for this process:

/**
 * @module scripts/read-hidden.js
 * @fileoverview A helper file for reading hidden files
 * @exports readHidden this is the function for reading hidden credientials
 */

/**
 * @function readHidden
 * @description This reads the hiddenCreds file for db connections
 * @param None
 */
exports.readHidden = function() {
  return new Promise(function(resolve, reject) {
    const fs = require("fs");
    fs.readFile('hiddenCreds', (err, data) => {
      if (err) {
        console.log(err);
        reject(err);
      } else {
        json = JSON.parse(data.toString());
        resolve(json);
      }
    });
  });
}