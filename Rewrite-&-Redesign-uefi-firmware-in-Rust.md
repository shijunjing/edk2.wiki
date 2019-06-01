### Why?
* Modern firmware need modern programming language.
* Modern firmware != simply adopt Linuxboot/Coreboot/Uboot etc. Linux-based solutions also have inherent drawbacks
### Rust background and useful links:
* https://www.rust-lang.org/
* https://www.rust-lang.org/what/embedded
* Stanford Seminar The Rust Programming Language: https://www.youtube.com/watch?v=SZvs15hC81U
* Rust channel: https://www.youtube.com/channel/UCaYhcUwRBNscFNUKTjgPFiA
* [Chinese] RustCon Asia 2019 - Alex: How to learn Rust Efficiently: https://www.youtube.com/watch?v=Wckt95rYpxE
### Current Goal
* Enable the Rust build tool-chain and necessary boot-time library in edk2 for single Rust module interoperability. 

### Working notes
### 20190601
```
jshi19@ub2-uefi-b01:~$ curl https://sh.rustup.rs -sSf | sh
Need exit and login again to update PATH env
jshi19@ub2-uefi-b01:~$ cargo install cargo-binutils
```