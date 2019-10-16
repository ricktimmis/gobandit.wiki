You’re going to need to have Git and GoLang installed, for Ubuntu users we can use the snap package manager which will provide us a contained environment accessible to our local user. I have also provided some instructions for installation with apt, suitable for system wide installation on Debian distributions.

`snap install golang git-ubuntu`

`sudo apt  install golang git`

The next step is to checkout a copy of the GoBandit code, and with Go now installed this is as simple as.

`go get github.com/ricktimmis/gobandit`

The next step is to use Go get to retrieve the various dependencies.

`go get -v github.com/veandco/go-sdl2/{sdl,img,mix,ttf}`

With go installed you should find a new /go folder in your home directory. This is the standard Go path or $GOPATH and usually contains  /bin /pkg /src folders, and at a minimum a /src folder (Go creates /bin and /pkg on the fly as required). The src folder contains a /github.com folder, within which resides a /ricktimmis folder and inside of it the /gobandit folder. This structure provides a consistent format for the management of source code and dependencies. When written as /go/src/github.com/ricktimmis/gobandit it makes sense, and it is easy to copy from the github.com stub and paste into a browser to get directly to the code on github, or other hosting service.

Running the tests.

`go test`

Getting the game up and running from the /gobandit directory

`go build -o gobandit.run -i ../gobandit`
`./gobandit.run` 