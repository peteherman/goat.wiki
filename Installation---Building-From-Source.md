You may install & use GoAT via two methods: Download & installation of a released binary, building GoAT from source.

## Building from Source
Before building GoAT from source you must ensure your system has the following:
- An installation of Go (GoAT has been built beginning with go1.19.2)
- An installation of Git

To build GoAT from source simply perform the following:
- clone the GoAT repository

    `git clone git@github.com:peteherman/goat.git`
- cd into the newly clone repository

    `cd goat`
- Build the goat binary

    `go build`
- Install the newly built binary

    `go install`
- Done!

Still having issues? Check to ensure your go installation path (where `go install` binaries go) is added to your PATH environment variable)