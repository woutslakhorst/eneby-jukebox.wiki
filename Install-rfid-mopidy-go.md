As you can see I didn't provide any binaries, cross-compiling for an ARM cpu from a Mac is a pain-in-the-ass. So I ended up installing golang and just used `go get`.

```
sudo apt-get install golang-go
```

Setup your path stuff and add it to `.bashrc`. Then just:

```
go get github.com/woutslakhorst/eneby-jukebox/rfid-mopidy-go
```

If `$gopath/bin` has been added to your path then the executable should be available.