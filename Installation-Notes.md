# Installing Swiftarr on Your Computer\*

\* If your computer is a Macintosh

## Basics

Swiftarr uses both Postgres and Redis as database stores. You'll need both of these databases up and running.

Swiftarr uses GD for image manipulation, and also links with jpeglib directly because of cases where GD is bad at its job. GD uses jpeglib, but chooses to ignore orientation directives in jpeg files, which necessitates a workaround.

Swiftarr is Swift code, so you'll need the swift compiler toolchain installed. If you're on a Mac, just install Xcode.

Not absolutely necessary, but I've been using [Homebrew](https://brew.sh) to install packages. Homebrew is a MacOS package manager, similar to apt or yum. During installation we'll also use Swift Package Manager (SPM), although SPM is really for source code packages, whereas Homebrew is mostly for compiled products that could be installed with an installation app.

## Steps

1. Clone the Swiftarr repo with Git. [Get it here.](https://github.com/challfry/swiftarr/)
2. Install Postgres. I used https://www.postgresql.org/download/macosx, which lists several options for installs; I chose the interactive installer by EDB, but other options should work fine. Homebrew install is an option, given that everything else installs with Homebrew I may just use that in the future.
3. Install Redis: I used `brew install redis`. 
4. Install GD: I used `brew install gd`.
5. You’ll need to either run `swift package update` or “Update to latest package versions” within Xcode.
6. Build and run the Migrate scheme in Xcode. Hit y in the Debug area when it asks you if you want to do a bunch of migrations.
7. Once migrate completes successfully, switch to the 'Run' scheme and run it. If it works, it'll tell you "Server starting on http://192.168.0.1:8081"

## More Info on Postgres

During Postgres install you'll need to make a Postgres user. You'll then need to set up Swiftarr to auth with that user and password. You can look at the fn `databaseConnectionConfiguration()` in `configure.swift` to see the relevant environment variables.

You'll also need to create the `swiftarr` database. `CREATE DATABASE swiftarr` from the psql command line should suffice.

## More info On Redis

If you install redis locally you'll need to run `redis-server` from the command line to get it up and running.

## Installing with Docker

Docker is kinda-sorta a VM. It's a container solution for running server services, popular because there's lots of services that are Dockerized and you just grab the container and launch them.

1. Install Docker [Link](https://www.docker.com/).
2. Run ./scripts/instance.sh up from the swiftarr directory to create and launch postgres and redis Docker containers.
3. Continue with Step 4: Install GD, in the above list.

## Apple Silicon

If you're running on Apple Silicon, you need ARM versions of the libraries you link against. Mostly this means GD and jpeglib. Homebrew will install these, but it puts them in /opt/homebrew/Cellar instead of in /usr/local/Cellar. I had to massage the include and linker paths when building on an ARM mac. I'll eventually fix this up by including both paths in the project. This also means that you may run into problems doing Release builds as it'll try to build both ARM and X86/64 and make a fat binary. Soon™.