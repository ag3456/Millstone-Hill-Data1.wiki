##  Downloading Wget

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

## Downloading files from API

I've written a madrigalDownloadData.m with inspiration from the Example code provided by Madrigal. 

I've specified the start data and end data of the files that I want to access along with the machine code. As of now, it's being used a script, rather than a function but can be easily converted. It is commented in the code below: 

```
startdate = datenum('08/01/2017');
enddate = datenum('08/31/2017');
PATH = getenv('PATH');
madurl = 'http://madrigal.haystack.mit.edu/madrigal';
cgiurl = getMadrigalCgiUrl(madurl);

% List all instruments, and their latitudes and longitudes:'
instArray = getInstrumentsWeb(cgiurl);

% now list all experiments from local Madrigal site with mlh (code 30) in
expArray = getExperimentsWeb(cgiurl, 30, startdate, enddate, 1);

%list files from this experiment 
%these files are the different modes for the experiment
expFileArray = getExperimentFilesWeb(cgiurl, expArray(10).id);

% download that data file in simple format
result = madDownloadFile(cgiurl, expFileArray(12).name, sprintf('/Users/ashakigumbs/Documents/MATLAB/Research_Semeter_Group/madmatlab/Zenith+single-pulse+basic+parameters.hdf5'), 'Ashaki Gumbs', 'agumbs@bu.edu', 'Boston University', 'hdf5');
```

Madrigal also offers a globalDownload.m function that will download all of the files from a specific instrument within a given date. However, it is difficult to sort through the names without have to reference the expFileArray.m matrix. 




