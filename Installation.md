Various ways to install this app are listed here.

## Go Install

You need to have [go](https://go.dev) installed on the system

```bash
go install github.com/vdjagilev/nmap-formatter/v3@latest
```

## Docker

No actual installation is needed here, you can simply run this command:

```bash
# /path/to/xml/file.xml is file on your machine
docker run -v /path/to/xml/file.xml:/opt/file.xml ghcr.io/vdjagilev/nmap-formatter:latest json /opt/file.xml
```

## Download Binary

Choose version from Release page, choose correct architecture and download it:

```bash
VERSION=v3.0.0
curl https://github.com/vdjagilev/nmap-formatter/releases/download/$VERSION/nmap-formatter-linux-amd64.tar.gz --output nmap-formatter.tar.gz -L
tar -xzvf nmap-formatter.tar.gz
./nmap-formatter --help
```

## Source Code (compile)

```bash
git clone git@github.com:vdjagilev/nmap-formatter.git
cd nmap-formatter
go mod tidy
go build
# or 
go run . html path/to/nmap.xml
```

## NixOS

Install temporarily

```bash
# nix-shell
nix-shell -p nmap-formatter
```

or

```bash
# nix-env
nix-env -iA nixos.nmap-formatter
```

Thanks to [Fabian Affolter](https://github.com/fabaff) <[mail@fabian-affolter.ch](mailto:mail@fabian-affolter.ch)> for maintaining NixOS part.