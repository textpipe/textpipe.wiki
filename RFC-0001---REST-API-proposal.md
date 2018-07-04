# Problem: 
TextPipe is a standalone library that required to be added from a separate library. This document describes a separate package to run the TextPipe within a Web Wrapper

# Solution:

Create a very simple Flask based solution to serve the functionality that is available within the TextPipe/Doc as separate items. The system will dynamically iterate through the functions(aka reflection) within the class and expose them as endpoints.

The functionality will require a text input as JSON body and output as JSON. 

```
http post localhost:10555/language text="This is our long message" --json
```

/index 
-> Displays the available functions

Each of the incoming requests should specify the text that will be processed. 

```
/ents
/language
/nsents
/nwords
/complexity
```