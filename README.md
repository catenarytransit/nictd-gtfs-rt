# nictd-gtfs-rt

Alerts for NICTD (South Shore Line).

The rest of the GTFS-RT data should currently be obtained from ETA SPOT. However, the data is a bit nonstandard, and might not work in your app.

* https://s3.amazonaws.com/etatransit.gtfs/southshore.etaspot.net/position_updates.pb
* https://s3.amazonaws.com/etatransit.gtfs/southshore.etaspot.net/trip_updates.pb

## Contributing

### Dependencies

[Install Rust](https://www.rust-lang.org/tools/install). If Rust is already installed, use `rustup update` to update.

Make sure the OpenSSL headers and the Protobuf compiler (`protoc`) are installed. For example:

```bash
# Debian
sudo apt install libssl-dev protobuf-compiler
# openSUSE
sudo zypper in libopenssl-3-devel protobuf-devel
```

### Testing

Then you can test the library using

```bash
cargo test
```

The live NICTD endpoint smoke test is opt-in (`cargo test test_train_feed -- --ignored`).

If you want to see the output on `stdout`, use

```bash
cargo test -- --nocapture
```

## Contact

Please join us on discord to help us work on this!!! 

https://discord.gg/yVV6dguwtq

### More information

This package uses [gtfs-realtime](https://docs.rs/gtfs-realtime). The alerts converter does not read static GTFS and is independent of the downstream `gtfs-structures` version.