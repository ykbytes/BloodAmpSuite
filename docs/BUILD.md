# Build BloodAmpSuite on Linux

The release was built on x86-64 with [Blood 0.0.26](https://github.com/anomalyco/blood), Clang and LLVM 19. Install the Blood toolchain and put its binaries on PATH. On a Debian-based system, install the development packages for the system libraries.

```bash
sudo apt install build-essential clang-19 llvm-19 libx11-dev libcairo2-dev libatomic1
export BLOOD_TOOLCHAIN=local
export BLOOD_CC="$(command -v clang-19)"
export PATH="/usr/lib/llvm-19/bin:$PATH"
```

From the repository root, run the following in Bash.

```bash
set -e
blood check
blood lint
blood test
mkdir -p build
blood build bloodampsuite --release --emit cdylib -o build/bloodamp.so
lv=build/lv2/BloodAmpSuite.lv2
vs=build/vst3/BloodAmpSuite.vst3/Contents
mkdir -p "$lv/Notices" "$vs/x86_64-linux" "$vs/Resources/Notices"
cp -R lv2/BloodAmpSuite.lv2/. "$lv/"
cp build/bloodamp.so "$lv/"
cp build/bloodamp.so "$vs/x86_64-linux/BloodAmpSuite.so"
cp -R assets "$lv/"
cp -R assets "$vs/x86_64-linux/"
cp -R LICENSE CREDITS.md licenses "$lv/Notices/"
cp -R LICENSE CREDITS.md licenses "$vs/Resources/Notices/"
ldd -r build/bloodamp.so
```

Check for unresolved libraries. Copy the complete bundle from each desired format to the corresponding host scan path. Keep backups of older builds outside scan paths.

```bash
mkdir -p ~/.lv2 ~/.vst3
cp -R build/lv2/BloodAmpSuite.lv2 ~/.lv2/
cp -R build/vst3/BloodAmpSuite.vst3 ~/.vst3/
```

## Verification

Run the Steinberg validator on the full VST3 bundle if available. The processor accepts stereo float32 at 32–192 kHz. The validator probes unsupported rates as well, so check the final test totals.

In a fresh host session, load each format separately, open the editor, select a FretShift preset, save, reopen and render the same input. Compare the PCM samples. WAV headers can contain different metadata.

The optional local Studio bank is read from a compatible rig.bin beside the shared object at instantiation. Leave it absent to reproduce the public signal path. Never package a private bank.
