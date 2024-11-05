# Compile goCLI Yourself

This page provides instructions on compiling goCLI from source, ideal if you want to customize the tool or contribute to its development.

## Prerequisites

To compile goCLI, you will need:
- **Go programming language** (latest stable version recommended)
- **Git** for cloning the repository

Ensure both `go` and `git` are added to your system's PATH.

## Cloning the Repository

Start by cloning the goCLI repository:
```bash
git clone https://github.com/YourUsername/goCLI.git
cd goCLI

go mod init goCLI #only use when go.mod was not downloaded
go mod tidy
go run main.go #for testing if the dependencies were downloaded

go build