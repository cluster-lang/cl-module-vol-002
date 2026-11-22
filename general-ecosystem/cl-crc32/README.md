# cl-crc32: Pure Cluster IEEE 802.3 CRC-32 Checksum Algorithm

> **Author**: zk-mohammad <ZaidKhan-alamgir@proton.me>  
> **License**: CCFL v2.0  
> **Repository**: `modules/cl-crc32`  

A 100% pure Cluster implementation of the IEEE 802.3 32-bit Cyclic Redundancy Check (CRC-32) standard used in Ethernet, ZIP, PNG, and gzip formats.

Zero `cpp_inject`, zero `extern "C"`, zero external dependencies.

## Features
- **Standard Polynomial**: Built on `0xEDB88320` reversed polynomial representation.
- **256-Entry Lookup Table**: Generates optimized lookup tables directly in pure Cluster.
- **String and Raw Byte Formats**: Full support for both string payloads and binary vectors.
- **Formatted Hex Outputs**: Generates standard lowercase 8-digit hexadecimal hashes (`crc32_hex`).

## Quickstart

```cluster
import "cl-crc32/crc32.zk"

fn main():
    checksum := crc32("123456789")     // 3421780262
    hex_str  := crc32_hex("123456789") // "cbf43926"
```
