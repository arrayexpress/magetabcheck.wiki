Welcome to MageTabCheck wiki!

* List Of Checks
  * [[IDF Checks|List Of IDF Checks]]
  * [[SDRF Checks|List Of SDRF Checks]]
* Release Notes
  * [1.1](https://github.com/arrayexpress/magetabcheck/blob/develop/doc/ReleaseNotes-1.1.md) 
  * [1.0](https://github.com/arrayexpress/magetabcheck/blob/develop/doc/ReleaseNotes-1.0.md) 

## Command Line Usage
Download the [latest jar](https://github.com/downloads/arrayexpress/magetabcheck/magetabcheck-1.0-jar-with-dependencies.jar) and run:  

```shell
java -jar magetabcheck-1.1-jar-with-dependencies.jar /path/or/url/to/idf
```
where `/path/or/url/to/idf` could be a local path to idf file or an URL.

Additional Java options:

* `-Defo.cachedir=/efo/cache/dir` - to cache EFO locally and prevent downloading it with every run
* `-Dchecker.debug=true` - to turn debug output on/off

E.g.
```shell
java -Dchecker.debug=true -jar magetabcheck-1.1-jar-with-dependencies.jar \
     http://www.ebi.ac.uk/arrayexpress/files/E-MTAB-868/E-MTAB-868.idf.txt

java -Defo.cachedir=/tmp/efo-cache -jar magetabcheck-1.1-jar-with-dependencies.jar \
     /Users/bob/my-experiments/E-MTAB-123/E-MTAB-123.idf.txt
```

## Maven dependency
TBA