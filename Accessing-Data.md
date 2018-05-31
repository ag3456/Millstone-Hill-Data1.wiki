# Accessing Data 

The Madrigal Database at Haystack Observatory offers functions to download data through an API. It is recommended that one downloads in hdf5 format since MATLAB has built in functions designed to work with these.

The designers of the Madrigal Database designed the madDownloadFile.m to use wget-a command function that collects data from a a server/website-instead of the built-in webread function that MATLAB offers. For Windows users, download wget [here](https://wget.en.softonic.com). For MAC users, download wget [here]( https://brew.sh). For Linux users, download wget [here](https://www.tecmint.com/10-wget-command-examples-in-linux/). 

Once you have wget installed, you must know where it is installed on your computer. Once this information is known, go to your madDownloadFile.m downloaded from the Madrigal Database (find link to download all of the functions [here](http://madrigal.haystack.mit.edu/madrigal/madDownload.html)). Then, after your function line, include this: 

```
PATH = getenv('PATH');
setenv('PATH', [PATH ':/usr/local/desiredpath'])
```

Mine looks like this: 

```
PATH = getenv('PATH');
setenv('PATH', [PATH ':/usr/local/Cellar/wget/1.19.5/bin'])
```