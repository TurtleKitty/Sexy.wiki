## fetch

This function does an HTTP GET on the given uri and returns the result as a [[text|text]].

```scheme
(fetch "http://okmij.org/")
"<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.01 Transitional//EN\"\n   \"http://www.w3.org/TR/html4/loose.dtd\">\n<HTML><HEAD><TITLE>This FTP site</TITLE>\n<meta http-equiv=\"Content-type\" content=\"text/html;charset=UTF-8\">\n</HEAD>\n<BODY BGCOLOR=\"#FFFFFF\">\nYou are probably looking for<br>\n<a href=\"http://okmij.org/ftp/\">http://okmij.org/ftp/</a>\n</BODY></HTML>\n"
```
