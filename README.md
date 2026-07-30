# Himeko•NovaHSR 
#### A server emulator written in Zig for a beautiful game (4.5).

![Screenshot](Screenshot.png)

Base on [himeko-nova-sr](https://git.xeondev.com/HonkaiSlopRail/himeko-nova-sr)

## Requirements
- [Zig 0.14.1 x64](https://ziglang.org/download/0.14.1/zig-x86_64-windows-0.14.1.zip)

## Running

### From source

Windows:
```
git clone https://github.com/c976/himeko-nova-hsr
cd himeko-nova-sr
zig build run-dispatch
zig build run-gameserver
```

### Setup launcher.exe

Copy `launcher.exe` and `hkprg.dll` from launcher folder inside himeko-nova-sr and paste them inside your client folder.
Then open your `launcher.exe` with administrator.

### Using Pre-built Binaries
Navigate to the [Releases](https://github.com/c976/himeko-nova-hsr/releases)
page and download the latest release for your platform.

## Connecting
Get 4.4.5X client: [Gofile](https://gofile.io/d/yOz1V6), [Transfer](https://transfer.it/t/1OsknNwDRZQC)

## Functionality (work in progress)
- Login and player spawn
- Test battle via calyx
- MOC/PF/AS simulator with custom stage sellection
- Anomaly Arbitration (Challenge Peak)
- Starward Mode (Challenge Tierce)
- Gacha simulator 
- Support command for Sillyism

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss
what you would like to change, and why.