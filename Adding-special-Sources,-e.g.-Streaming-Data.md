This is quite easy, if you know the technique.

However you need two things:

1. A Playlist/Album group, to place the special Source to:
2. A full definition of the source

So lets start with the playlist.

# Generate a playlist item

It is also basically  available [here](https://github.com/yorns/zeroPlayerBuild/wiki/Get-started-and-work-with-the-zero-player)

Log in to your raspberry pi, if you need to.

Add a new file to the directory **playlistJson** on your resource direcory (/var/audioserver on the raspberry pi)

and add something like the following lines into a file (whateverName). The name extension, however, must be json.

```
{
    "Name": "My Playlist",
    "Performer" : "Yorn",
    "Extension" : ".png",
    "Items" : [
    { "Id" : "MyStream" },
    ] ,
    "Image": " .... "
 }
```
How the Items will go to part two of this chapter. However, the Image must be added as as **base64** here in the Image section.

So find a nice image, reduce the size (e.g. by convert by imagemagick) and convert it to base64 (you can find multiple converters on the net). What is important is, that you really only add the image information as it is (no additional data for the data type). Therefor you need to add the **"Extension"** for the delivery above.
