# Direct native interop with JNIgen – notes and plan

> **Status:** planned, implementation postponed. This document only records what changed in Flutter's native interop, how JNIgen compares with Pigeon, and the plan for the "Battery Direct" practice project. No code in this repository uses JNIgen yet.

## 1. What changed (Flutter 3.50 / Dart 3.14, November 2026)

Flutter 3.50 announced that **direct native interop is stable**:

| Tool | Connects Dart to | Status |
|---|---|---|
| **JNIgen** | Java / Kotlin (Android) | ✅ Stable (new in 3.50) |
| **FFIgen** – Objective-C | iOS / macOS APIs | ✅ Stable (new in 3.50) |
| **FFIgen** – C | C libraries on any platform | ✅ Stable (for years) |
| FFIgen – Swift | Swift via `@objc` only | 🧪 Experimental |
| **Pigeon with native interop** (`useJni` / `useFfi`, Pigeon v30+) | Pigeon contract on top of JNIgen / FFIgen | 🧪 Preview – not for production yet |
| Platform channels (`MethodChannel`, `EventChannel`, …) | All platforms | ✅ Supported, **not deprecated** |
| Pigeon over platform channels (this repo today) | All platforms | ✅ Stable |

Other changes worth knowing:

- **Recommendation for new projects:** the platform channels docs now say Pigeon, FFIgen and JNIgen are recommended for new projects; platform channels remain for simple message passing and existing code.
- **Pigeon's direction:** Pigeon v30+ can generate code that uses JNIgen / FFIgen instead of platform channels, switched on in `@ConfigurePigeon` (`KotlinOptions(useJni: true)`, `SwiftOptions(useFfi: true)`). The Flutter team wants feedback before making it the default way to build plugins. Windows and Linux keep using platform channels.
- **JNIgen configuration:** the old `jnigen.yaml` format is **deprecated**; the current format is a Dart script (for example `tool/jnigen.dart`) using `JniGenerator`.
- **Native C code:** since Flutter 3.38, `flutter create --template=package_ffi` with **build hooks** (`hook/build.dart`) is the recommended way to compile and bundle C code, without OS-specific build files.
- **iOS:** apps use the `UISceneDelegate` lifecycle by default (Flutter 3.41+); channels should be created in `didInitializeImplicitFlutterEngine`.

## 2. What "Dart calls native APIs directly" means

```
Platform channels / Pigeon (this repo today):
Dart → encode → bytes → channel → decode → Kotlin runs → encode → bytes → decode → Dart
       always asynchronous, serialization in both directions

Direct interop (JNIgen / FFIgen):
Dart ──── generated Dart bindings ────► existing Java/Kotlin/Obj-C/C API ──► result
       no messages, no serialization, can be synchronous, can run on background isolates
```

## 3. Pigeon vs JNIgen vs FFIgen

All three are **code generators**, but they work in opposite directions. **Pigeon** starts from a Dart contract you design and generates the communication code on **both sides** (Dart and Kotlin/Swift); you still write the native implementation, and calls travel as asynchronous messages over platform channels. **JNIgen** (Java/Kotlin, Android) and **FFIgen** (C and Objective-C, mainly iOS/macOS) start from **native code that already exists** and generate **only Dart bindings**, so Dart calls those native APIs directly – even synchronously – with no channel and no native code to write; in exchange, you handle threading and native memory yourself.

| | Pigeon | JNIgen | FFIgen |
|---|---|---|---|
| Input | Dart contract you design | Existing Java/Kotlin classes, `.jar` / `.aar`, Android SDK | Existing C / Objective-C headers |
| Generates | Dart **and** native plumbing | **Dart only** | **Dart only** |
| Native code you write | The implementation (e.g. `BatteryHostApiImpl.kt`) | None for existing APIs | None for existing APIs |
| Transport | Platform channels (or JNI/FFI in preview mode) | JNI | `dart:ffi` |
| Calls | Always async | Sync (or async if you choose) | Sync (or async if you choose) |
| Platforms | All | Android | iOS, macOS, and C on any platform |

### What you still handle

| You handle… | Pigeon | JNIgen / FFIgen |
|---|---|---|
| Writing native (Kotlin/Swift) logic | Yes | No – call existing APIs from Dart |
| Registering handlers in `MainActivity` | Yes | No |
| Native lifecycle (register / unregister listeners) | Yes, in Kotlin | Yes, from Dart |
| Async handling | Always `Future` / `Stream` | Your choice |
| **Threads** (don't block the UI, main-thread-only APIs) | Mostly handled by the channel | **You** – `Isolate.run`, `runOnPlatformThread` (`dart:ui`) |
| **Native memory** (JNI references, pointers) | Not needed | **You** – `release()`, `using(...)` + `releasedBy(arena)` |
| Push updates (streams, callbacks) | Easy – `@EventChannelApi` | Harder – implement Java interfaces from Dart, or poll |
| Mocking in widget tests | Mock the channel (`setMockStreamHandler`, …) | No channel to mock – inject a fake Dart class |

## 4. Trade-offs vs Pigeon

**Choose JNIgen / FFIgen when:**
- calls must be fast, frequent, or synchronous (e.g. many small calls, per-frame work);
- large raw data or native objects must pass without copying through messages;
- you want to call an existing Android / Apple API or SDK without writing a native wrapper;
- you need to call native code from a background isolate.

**Stay with Pigeon (over channels) when:**
- you need one typed API on **all** platforms (including Windows / Linux);
- push-style updates matter (streams are simple with `@EventChannelApi`);
- you prefer not to manage threads and native memory in Dart;
- performance is not critical (like reading the battery occasionally).

Costs of direct interop to keep in mind:
- Synchronous calls block the calling thread – slow native work on the UI isolate freezes the app; use `Isolate.run`.
- Some APIs must run on the platform thread (`runOnPlatformThread`).
- Every Java object returned to Dart holds a JNI global reference (hard limit of 50,000 active references); release them in loops.
- Dart callbacks from Java run on the isolate that created them; blocking both sides can deadlock.
- Android only for JNIgen; iOS needs FFIgen (and a Mac).

## 5. Planned project: "Battery Direct" (postponed)

Branch when implemented: `feature/jnigen-battery`.

Goal: read the battery by calling Android's `BatteryManager` **directly from Dart** with JNIgen – no Kotlin, no channel – next to the existing Pigeon screen, plus a benchmark comparing both.

```
Home
 ├── Pigeon (channels)   ← existing BatteryScreen, unchanged
 ├── Direct (JNIgen)     ← sync calls to Android APIs from Dart
 └── Benchmark           ← 1,000 calls Pigeon vs 1,000 calls JNIgen
```

### Prerequisites

- Flutter **3.50+** (this repo currently uses 3.47.2) – `flutter upgrade`.
- JDK 17–21 (this machine has Java 21).
- Packages: `flutter pub add jni dev:jnigen` (at the time of writing: `jni` 1.2.1, `jnigen` 1.1.1).
- On Windows, generation may need `jvm.dll` on `PATH` (`%JAVA_HOME%\bin\server`).
- `package:jni` builds native C code for Android through Gradle (CMake / NDK); the first build can take a while.

### Design decision: "live" updates by polling

JNIgen can implement Java **interfaces** from Dart, but `BroadcastReceiver` is an **abstract class**, and subclassing it from Dart is not shown in the docs. Instead:

- `context.registerReceiver(null, IntentFilter(ACTION_BATTERY_CHANGED))` returns the current **sticky** Intent immediately → level and charging state in one synchronous call.
- A `Timer.periodic` refreshes the reading every few seconds.

Lesson: **direct interop is pull** (Dart asks when it wants), **channels / Pigeon streams are push** (native sends when something changes).

### Planned steps and code sketches

> Sketches only. Generated class / method names (JNIgen renames overloads), `String` parameter types, and the exact API for getting the application `Context` must be checked against the real generated file before implementing.

**Step 1 – generator script `tool/jnigen.dart`** (run with `dart run tool/jnigen.dart`):

```dart
import 'dart:io';

import 'package:jnigen/jnigen.dart';

void main() async {
  final packageRoot = Platform.script.resolve('../');

  await JniGenerator(
    input: Input(
      // Existing Android classes to generate Dart bindings for
      classes: [
        'android.content.Context',
        'android.content.Intent',
        'android.content.IntentFilter',
        'android.os.BatteryManager',
      ],
      // Find android.jar through Gradle
      androidSdk: AndroidSdk(addGradleDeps: true, androidExample: packageRoot),
    ),
    output: Output(
      dart: DartOutput(
        path: packageRoot.resolve('lib/jnigen/android_battery.g.dart'),
        structure: OutputStructure.singleFile,
      ),
    ),
  ).generate();
}
```

Output: `lib/jnigen/android_battery.g.dart` – **Dart only**. No Kotlin is generated or written.

**Step 2 – `lib/direct/direct_battery.dart`:** the same Android calls as `BatteryHostApiImpl.kt` / `BatteryStreamHandler.kt`, written in Dart:

```dart
typedef DirectBatteryReading = ({int level, bool isCharging});

class DirectBattery {
  // One-time level, synchronous
  int readLevel() {
    return using((arena) {
      final batteryManager = _context()
          .getSystemService(Context.BATTERY_SERVICE)!
          .as(BatteryManager.type)
        ..releasedBy(arena); // free the JNI reference when the block ends
      return batteryManager.getIntProperty(
        BatteryManager.BATTERY_PROPERTY_CAPACITY,
      );
    });
  }

  // Level + charging from the sticky ACTION_BATTERY_CHANGED intent
  DirectBatteryReading read() {
    return using((arena) {
      final filter = IntentFilter(Intent.ACTION_BATTERY_CHANGED)
        ..releasedBy(arena);
      final intent = _context().registerReceiver(null, filter)!
        ..releasedBy(arena);

      final level = intent.getIntExtra(BatteryManager.EXTRA_LEVEL, -1);
      final scale = intent.getIntExtra(BatteryManager.EXTRA_SCALE, -1);
      final status = intent.getIntExtra(BatteryManager.EXTRA_STATUS, -1);

      return (
        level: level * 100 ~/ scale,
        isCharging: status == BatteryManager.BATTERY_STATUS_CHARGING ||
            status == BatteryManager.BATTERY_STATUS_FULL,
      );
    });
  }

  // Application Context from package:jni – exact API to verify
  Context _context() => throw UnimplementedError();
}
```

**Step 3 – `lib/direct/direct_battery_screen.dart`:** synchronous reads – no `Future`, no loading state, no `mounted` check:

```dart
class DirectBatteryScreen extends StatefulWidget {
  DirectBatteryScreen({super.key, DirectBattery? battery})
    : battery = battery ?? DirectBattery(); // injectable for tests

  final DirectBattery battery;

  @override
  State<DirectBatteryScreen> createState() => _DirectBatteryScreenState();
}

class _DirectBatteryScreenState extends State<DirectBatteryScreen> {
  late DirectBatteryReading _reading = widget.battery.read(); // sync
  Timer? _timer;

  @override
  void initState() {
    super.initState();
    // "Live" by polling: direct interop is pull, not push
    _timer = Timer.periodic(const Duration(seconds: 2), (_) {
      setState(() => _reading = widget.battery.read());
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  // build(): level, charging text, "Read now (sync)" button
}
```

**Step 4 – `lib/benchmark_screen.dart`:** measure the cost of the message round trip:

```dart
Future<void> _run() async {
  const calls = 1000;

  final pigeon = Stopwatch()..start();
  for (var i = 0; i < calls; i++) {
    await _hostApi.getBatteryLevel(); // channel: async message round trip
  }
  pigeon.stop();

  final direct = Stopwatch()..start();
  for (var i = 0; i < calls; i++) {
    _directBattery.readLevel(); // JNI: direct synchronous call
  }
  direct.stop();

  setState(() {
    _result = (pigeon.elapsedMicroseconds, direct.elapsedMicroseconds);
  });
}
```

**Step 5 – home menu in `main.dart`** linking the three screens; `BatteryScreen` stays unchanged.

**Step 6 – tests:** there is no channel to mock and JNI cannot run in `flutter test`, so the screen receives a fake:

```dart
class FakeDirectBattery implements DirectBattery {
  @override
  DirectBatteryReading read() => (level: 80, isCharging: true);

  @override
  int readLevel() => 80;
}
```

**Step 7 – README and roadmap**, then a pull request.

### Planned files

| File | Change |
|---|---|
| `pubspec.yaml` | + `jni`, + `jnigen` (dev) |
| `tool/jnigen.dart` | Generator config |
| `lib/jnigen/android_battery.g.dart` | **Generated**, Dart only |
| `lib/direct/direct_battery.dart` | Dart calls Android directly |
| `lib/direct/direct_battery_screen.dart` | Direct screen |
| `lib/benchmark_screen.dart` | Pigeon vs JNIgen benchmark |
| `lib/main.dart` | Home menu |
| `test/direct_battery_screen_test.dart` | Fake-based widget tests |
| Kotlin files | **No changes** |

### Open items to verify before implementing

- Exact `package:jni` API for the application `Context` (the docs example uses `androidActivity(PlatformDispatcher.instance.engineId!)` for the Activity).
- Generated names for overloaded constructors and methods, and how Java `String` constants / parameters appear in Dart.
- Whether `registerReceiver(null, …)` needs to run on the platform thread.
- Whether CI (`flutter analyze`, `flutter test`) needs extra setup once `package:jni` is a dependency.

## Sources

- [Native interop – Flutter docs](https://docs.flutter.dev/interop)
- [JNIgen – Flutter docs](https://docs.flutter.dev/interop/jnigen)
- [FFIgen – Flutter docs](https://docs.flutter.dev/interop/ffigen)
- [Pigeon – Flutter docs](https://docs.flutter.dev/interop/pigeon)
- [dart:ffi – Flutter docs](https://docs.flutter.dev/interop/dart-ffi)
- [Bind to native code using FFI – Flutter docs](https://docs.flutter.dev/interop/bind-native-code)
- [Platform channels – Flutter docs](https://docs.flutter.dev/platform-integration/platform-channels)
- [Announcing stable direct native interoperability – Flutter blog](https://flutter.dev/blog/stable-native-interop)
- [What's new in Flutter 3.50 – Flutter blog](https://flutter.dev/blog/whats-new-in-flutter-3-50)
- [jnigen on pub.dev](https://pub.dev/packages/jnigen)
- [jni on pub.dev](https://pub.dev/packages/jni)
