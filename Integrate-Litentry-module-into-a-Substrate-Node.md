#Integrate Litentry module into a Substrate Node

Basically follow this [guide](https://substrate.dev/docs/en/tutorials/creating-a-runtime-module) to integrate it.

## Trouble Shooting

#### Couldn't find wasm file
```
Couldn't read src/../runtime/wasm/target/wasm32-unknown-unknown/release/litentry_runtime_wasm.compact.wasm: No such file or directory (os error 2)
```
First run `./scripts/build.sh` to get the wasm binary.

#### Runtime is not updated

Delete the `target` folder under node templates root, and run 

```
cargo build --release
./target/release/litentry purge-chain --dev
./target/release/litentry --dev
```
