# esp32-platformio-library-template functional bug audit

2026-12-25 · [`main` at `34e0b2262822`](https://github.com/janhavelka/esp32-platformio-library-template/commit/34e0b226282248ad5bfee20da8f842a67a6fecae)

**6 confirmed functional bugs.**

## Scope and evidence

Reviewed the complete starter build flow, PlatformIO environments and CI matrix, example board configuration and CLI commands, generated version metadata, and the public begin/tick/end API and implementation.

Compiled and ran the original YourLib.cpp with GCC and a minimal Arduino GPIO spy. At a first tick of 0x80000000, the count stayed zero. With intervalMs=0xFFFFFFFF, ticks at 0, 1, and 2 ms produced three periodic actions. Configuring GPIO 256 returned OK and issued GPIO operations on pin 0. Exercised the unchanged version script using the installed SCons 4.11.1 SConscript invocation, which exposed `__name__` as SCons.Script and no `__file__`. The script returned without writing Version.h, whereas direct Python execution produced it. Inspected installed Arduino ESP32 headers and board variants, which confirm that ESP32-S2 GPIO count is 47. The [hosted build for the audited commit](https://github.com/janhavelka/esp32-platformio-library-template/actions/runs/50617785323) passed both examples for S2 and S3. No local firmware build or physical test was run.

[`README.md:7-48`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/README.md#L7-L48) · [`README.md:50-120`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/README.md#L50-L120) · [`README.md:171-187`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/README.md#L171-L187) · [`platformio.ini:1-105`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/platformio.ini#L1-L105) · [`.github/workflows/ci.yml:9-34`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/.github/workflows/ci.yml#L9-L34) · [`library.json:2-35`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/library.json#L2-L35) · [`scripts/generate_version.py:14-134`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/scripts/generate_version.py#L14-L134) · [`include/YourLibrary/Version.h:27-53`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/Version.h#L27-L53) · [`include/YourLibrary/Config.h:24-39`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/Config.h#L24-L39) · [`include/YourLibrary/YourLib.h:44-78`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/YourLib.h#L44-L78) · [`src/YourLib.cpp:12-64`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L12-L64) · [`examples/00_compile_only/main.cpp:23-42`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/00_compile_only/main.cpp#L23-L42) · [`examples/01_basic_bringup_cli/main.cpp:22-150`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/01_basic_bringup_cli/main.cpp#L22-L150) · [`examples/common/BoardPins.h:46-48`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/common/BoardPins.h#L46-L48) · [`examples/common/Log.h:24-38`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/common/Log.h#L24-L38)

## 1. The SCons pre-build hook leaves the version header stale

[`platformio.ini:5-8`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/platformio.ini#L5-L8) · [`scripts/generate_version.py:40-46`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/scripts/generate_version.py#L40-L46) · [`scripts/generate_version.py:133-134`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/scripts/generate_version.py#L133-L134) · [`include/YourLibrary/Version.h:41-53`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/Version.h#L41-L53)

**Reproduction** Change library.json from 0.1.0 to 0.1.1 and build a CLI environment, or remove Version.h and build it.

**Observed behavior** The tracked header remains stale and the CLI displays outdated version, commit and build time. Without the tracked header the build cannot include it. PlatformIO executes the extra script as a SCons script, where the __main__ guard is false. Calling main directly also needs a SCons-compatible way to resolve the project directory because __file__ is absent.

**Recommended fix** Use a PlatformIO/SCons entry point with the project directory supplied by the environment and retain explicit standalone invocation if desired.

**Regression test** Run the actual extra-script path with a modified manifest and a missing output header. Require it to generate the current version and compile the CLI.

## 2. ESP32-S2 examples configure a nonexistent LED pin

[`platformio.ini:52-61`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/platformio.ini#L52-L61) · [`examples/common/BoardPins.h:46-48`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/common/BoardPins.h#L46-L48) · [`examples/00_compile_only/main.cpp:25-31`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/00_compile_only/main.cpp#L25-L31) · [`examples/01_basic_bringup_cli/main.cpp:82-91`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/examples/01_basic_bringup_cli/main.cpp#L82-L91)

**Reproduction** Run either example for the declared ESP32-S2 target and enable the periodic LED action.

**Observed behavior** Both examples configure GPIO48 even though ESP32-S2 GPIO numbering ends at 46. The compile-only example cannot blink the LED and the CLI reports a successful start despite an impossible pin. The configured Saola-1 Arduino variant identifies its onboard RGB LED on GPIO18.

**Recommended fix** Use target-appropriate LED configuration, including the Arduino built-in RGB LED identifier where the board uses an addressable RGB LED, or disable LED output when there is no suitable pin.

**Regression test** Build both S2 examples and check the selected variant-dependent LED identifier. Confirm the configured output with the board or a target-aware GPIO test.

## 3. A first tick after half the millisecond clock range is ignored

[`src/YourLib.cpp:18-22`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L18-L22) · [`src/YourLib.cpp:46-55`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L46-L55) · [`include/YourLibrary/YourLib.h:66-78`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/YourLib.h#L66-L78)

**Reproduction** Start or restart the library when millis() is 0x80000000 or greater and call tick normally every iteration.

**Observed behavior** begin sets the deadline to zero regardless of current time. Signed-delta comparison interprets timestamps in the upper half of the 32-bit range as preceding zero and suppresses all periodic work until the clock wraps. A start at 24.9 days uptime can therefore stall for another 24.9 days.

**Recommended fix** Track whether the first action has run and execute it explicitly on the first tick, using that time to establish the next schedule.

**Regression test** Begin at 0x80000000 and at 0xFFFFFFFE, then require immediate first work and correct subsequent interval behavior across wrap.

## 4. Accepted long intervals can execute periodic work every call

[`include/YourLibrary/Config.h:37-39`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/Config.h#L37-L39) · [`src/YourLib.cpp:12-16`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L12-L16) · [`src/YourLib.cpp:51-55`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L51-L55)

**Reproduction** Set intervalMs to UINT32_MAX and call tick at times 0, 1 and 2.

**Observed behavior** The API accepts every positive uint32_t interval. For UINT32_MAX the signed deadline test interprets the far-future deadline as already expired and increments the tick count on each call rather than waiting the interval.

**Recommended fix** Use an elapsed-time comparison suitable for the advertised range or validate and document a maximum interval compatible with signed deadline arithmetic.

**Regression test** Exercise the largest accepted interval and the half-range boundary, requiring no early ticks or an INVALID_CONFIG result for unsupported intervals.

## 5. Invalid GPIO values can drive a different physical pin

[`include/YourLibrary/Config.h:25-27`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/include/YourLibrary/Config.h#L25-L27) · [`src/YourLib.cpp:12-30`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L12-L30) · [`src/YourLib.cpp:40-42`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L40-L42) · [`src/YourLib.cpp:57-61`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/src/YourLib.cpp#L57-L61)

**Reproduction** Pass ledPin=256 and a normal interval to begin, or select a GPIO that is not output-capable on the target.

**Observed behavior** The GPIO is narrowed to uint8_t without validation and begin reports success. In the reproduced case the library configures, writes, reads and later clears GPIO0 instead of the requested GPIO256, which can affect unrelated board functions.

**Recommended fix** Validate the full-width value and target output capability before any state or pin changes, accounting for an explicit disabled value and any supported Arduino built-in LED identifier.

**Regression test** Pass -1, 256, a nonexistent and an input-only GPIO, and a valid output. Require invalid inputs to return INVALID_CONFIG without issuing pin operations.

## 6. Generated metadata labels staged changes as clean

[`scripts/generate_version.py:14-37`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/scripts/generate_version.py#L14-L37) · [`scripts/generate_version.py:63-65`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/scripts/generate_version.py#L63-L65) · [`scripts/generate_version.py:111-116`](https://github.com/janhavelka/esp32-platformio-library-template/blob/34e0b226282248ad5bfee20da8f842a67a6fecae/scripts/generate_version.py#L111-L116)

**Reproduction** Edit and stage a tracked source file, leaving no unstaged changes, then invoke the version generator directly.

**Observed behavior** The generator uses git diff --quiet with no staged comparison. It reports clean although the build uses uncommitted source, misleading users who rely on the printed commit and status for firmware identity.

**Recommended fix** Use git status --porcelain or explicitly compare HEAD with both index and working tree, and distinguish command failure from a clean repository.

**Regression test** Generate metadata from clean, unstaged, staged-only and untracked source states. Verify the advertised dirty status for the uncommitted source cases.
