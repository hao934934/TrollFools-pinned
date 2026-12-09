# TrollFools

[now-on-havoc]: https://havoc.app/package/trollfools

[<img width="150" src="https://docs.havoc.app/img/badges/get_square.svg" />][now-on-havoc]

In-place tweak injection with insert_dylib and ChOma.  
Proudly written in SwiftUI.  

Expected to work on all iOS versions supported by opa334’s TrollStore (i.e. iOS 14.0 - 17.0).

## Pinned builds

Builds are produced from [hao934934/TrollFools@release](https://github.com/hao934934/TrollFools/tree/release) and published to [Releases](../../releases) of this repository.

Latest build number: **284** — advanced injection: choose which Mach-O a plug-in is written into (`Default Strategy` / `ProtobufLite3` / any framework or dylib under `Frameworks/`), plus the plug-in path style switch.

## Limitations

- [x] Removable system applications
- [x] Decrypted App Store applications (TrollStore applications)
- [x] Encrypted App Store applications with bare dynamic library

## Build

See GitHub Actions for the latest build status.  
PRs are always welcome.
