# Installing Quicktest

Quicktest is quite early in development (it's <7 days old). As such there's not a huge number of ways to install Quicktest.

## Prerequisites

Install the prerequisites for Quicktest.

*Note:* Installing Quicktest from the [Quickemu PPA](https://launchpad.net/~flexiondotorg/+archive/ubuntu/quickemu) will pull in Quickemu and most required dependencies.

- Quickget (part of Quickemu)
- Quickemu (runs the virtual machines)
- tesseract (performs the OCR on screenshots)
- imagemagick (convert command scales screenshots for better OCR performance)
- notify-send (optional) (sends a desktop notification on testcase pass or fail)
- ffmpeg (optional) (generates a timelapse from screenshots)

### Quickemu & Quickget

See the upstream [Quickemu installation instructions](https://github.com/quickemu-project/quickemu/wiki/01-Installation)

### Other requirements

On Ubuntu:

`sudo apt install tesseract-ocr imagemagick ffmpeg libnotify-bin`

## Quicktest

### From Source

*Clone the repo*

```bash
git clone https://github.com/quickemu-project/quicktest
```

### Debian package

For use on Debian-based systems there's a deb in the repo here. Alternatively install from the [Quickemu PPA](https://launchpad.net/~flexiondotorg/+archive/ubuntu/quickemu).

*Install from GitHub Releases*

- Download the deb from the [Quicktest releases](https://github.com/quickemu-project/quicktest/releases) page here on GitHub
- Install the deb

Take note to use the right version number, matching the one you downloaded.

`sudo apt install ./quicktest_0.2.1-1_all.deb`

### PPA package

*Install from the Quickget PPA*

Installing from the PPA will also pull in Quickemu

- Follow the instructions in the [Quickemu PPA](https://launchpad.net/~flexiondotorg/+archive/ubuntu/quickemu)
