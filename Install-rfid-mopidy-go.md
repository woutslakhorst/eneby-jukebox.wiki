As you can see I didn't provide any binaries, cross-compiling for an ARM cpu from a Mac is a pain-in-the-ass. So I ended up installing golang and just used `go get`.

```
sudo apt-get install golang-go
```

Setup your path stuff and add it to `.bashrc`. Then just:

```
go get github.com/woutslakhorst/eneby-jukebox/rfid-mopidy-go
```

If `$gopath/bin` has been added to your path then the executable should be available.

## Service

The executable should be started when the system starts up. Therefore I added a `rfid-mopidy.service` file in the repo. It has to be copied to the Pi and can be enabled via:

```
sudo systemctl daemon-reload
sudo systemctl enable rfid-mopidy.service
```