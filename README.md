# Big Brother

[简体中文](https://github.com/lihenggui/bigbrother/blob/main/README.zh-CN.md) · [User guide](https://github.com/lihenggui/bigbrother#readme) · [Source code](https://github.com/lihenggui/bigbrother) · [Report an issue](https://github.com/lihenggui/bigbrother/issues)

Big Brother shows which apps read your files, request device identifiers, or use sensors and sensitive permissions. Browse the timeline, look up a file, or open an app's history to see what it accessed. Use **Jail** to give selected apps separate storage, limit access to personal data, or block network access.

The app has no network access. Records stay on the device.

<p>
  <img src="https://raw.githubusercontent.com/lihenggui/bigbrother/v0.6.3/fastlane/metadata/android/en-US/images/phoneScreenshots/1_overview.png" width="31%" alt="Overview of access to private data">
  <img src="https://raw.githubusercontent.com/lihenggui/bigbrother/v0.6.3/fastlane/metadata/android/en-US/images/phoneScreenshots/2_app_detail.png" width="31%" alt="Files and data accessed by one app">
  <img src="https://raw.githubusercontent.com/lihenggui/bigbrother/v0.6.3/fastlane/metadata/android/en-US/images/phoneScreenshots/3_timeline.png" width="31%" alt="Timeline of app activity">
</p>

The screenshots use sample data.

## What LSPosed adds

- **Content providers** let Big Brother attribute file opens through MediaStore, the system file picker, and the download manager to the requesting app. For contacts, call logs, messages, and calendars, Big Brother records which collection an app queried without saving individual items.
- **System Framework** lets Jail give each isolated app a virtual Android ID, restrict advertising identifiers, hide other user-installed apps, and limit persistent file grants.

## Requirements

- Root access and Android 12 or later on arm64 or x86_64. On x86_64, Big Brother records only 64-bit apps.
- A GKI 2.0 kernel (5.10 or newer) with BTF enabled. Check that `/sys/kernel/btf/vmlinux` exists.
- An Xposed framework with API 101 or newer for the features above. Basic recording and most Jail controls work with root alone.

## Set up recording

1. Install the APK from [Releases](https://github.com/Xposed-Modules-Repo/li.mercury.bigbrother/releases/latest). It includes the root module.
2. Open Big Brother, grant root access, and tap **Set up recording**.
3. Enable Big Brother in LSPosed, keep the recommended scope including **System Framework**, and reboot.

To update, install the new APK over the existing app and open Big Brother once to update the root module.

## License

Big Brother is licensed under [GPLv3](https://github.com/lihenggui/bigbrother/blob/main/LICENSE). The eBPF programs and their shared types are licensed under [GPLv2 or later](https://github.com/lihenggui/bigbrother/blob/main/LICENSE-GPL-2.0).
