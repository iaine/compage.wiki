The flask server requires a config file to tell it where the Sparql endpoint is and the file system for saving the data. 

```SPARQL```
is the keyword for the sparql endpoint. This is assumed to be remote.  

```fs``` 
is the keyword for the  filesystem. 

eg

```
{
   "SPARQL": "http://127.0.0.1:5678/sparql",
   "fs": "../data"
}
```