**We will now edit Windows host file so that our computer can recognize our new domain name.**

***

### Step 1

Open the file `C:\WINDOWS\system32\drivers\etc\hosts`

![](http://i.imgur.com/8NY7D2K.png)

***

### Step 2

Add the following code snippet to the bottom and save the file.

```
127.0.0.1       localhost
127.0.0.1       developer.thenewboston.com
```

![](http://i.imgur.com/LFLJP9Q.png)

***

### Step 3

If you are not able to save the file in that folder due to permission settings, first save the file to your Desktop.
* Make sure that the file type selected is `All types (".")`

![](http://i.imgur.com/M94vqJx.png)

Once saved, drag and replace the file using Windows explorer. 

![](http://i.imgur.com/sP0UIxe.png)

***

Your local development environment is now ready. We can now [download and setup the project](https://github.com/thenewboston-developers/thenewboston-Social-Network/wiki/Forking-the-Repository).