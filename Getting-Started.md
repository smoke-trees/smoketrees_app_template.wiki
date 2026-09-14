# Getting Started

This walks a new developer from prerequisites to a running Stac app generated from the Mason brick.

## Prerequisites

- Flutter and Dart installed
- [Mason CLI](https://pub.dev/packages/mason_cli)
- The stac CLI
- Tailscale on the development computer when using `stac watch`

Install Mason:

```bash
dart pub global activate mason_cli
```

Install the stac CLI directly from the st_sdui monorepo:

```bash
dart pub global activate --source git --git-path packages/stac_cli --git-ref main https://github.com/smoke-trees/st_sdui.git
```

Verify both tools:

```bash
mason --version
stac --version
stac watch --help
```

If `stac` is not found, add Dart's global executable directory to `PATH`:

```text
Windows: %LOCALAPPDATA%\Pub\Cache\bin
macOS/Linux: $HOME/.pub-cache/bin
```

## Add the Template to a Flutter Project

Create a project if needed:

```bash
flutter create my_app
cd my_app
```

Initialize Mason in the Flutter project:

```bash
mason init
```

Add this brick from GitHub:

```bash
mason add smoketrees_app --git-url https://github.com/smoke-trees/smoketrees_app_template.git
```

For a local clone, use:

```bash
mason add smoketrees_app --path "/path/to/smoketrees_app_template"
```

Generate the files:

```bash
mason make smoketrees_app
```

Mason prompts for these values:

| Option | Default | Purpose |
|---|---|---|
| Project name | `my_stac_app` | Dart package name used by `pubspec.yaml` and imports |
| App description | `A Stac-powered Flutter application` | Package description |
| Include example screens? | `false` | Adds reference screens for learning |
| Include network layer? | `true` | Adds Dio networking and backend integration |
| Include Firebase? | `false` | Adds Firebase messaging and notification dependencies |

The post-generation hook (`hooks/post_gen/hook.dart:1`) runs `flutter pub get`, code generation (`dart run build_runner build --delete-conflicting-outputs`), and `stac build`. If the stac CLI was not available during generation, install it with the Git activation command above and run `stac build` manually.

### iOS Setup

After `mason make smoketrees_app`, update `ios/Podfile` for iOS. Ensure the platform is set to `15.0` and replace the Podfile contents with:

```ruby
platform :ios, '15.0'

# CocoaPods analytics sends network stats synchronously affecting flutter build latency.
ENV['COCOAPODS_DISABLE_STATS'] = 'true'

project 'Runner', {
  'Debug' => :debug,
  'Profile' => :release,
  'Release' => :release,
}

def flutter_root
  generated_xcode_build_settings_path = File.expand_path(File.join('..', 'Flutter', 'Generated.xcconfig'), __FILE__)
  unless File.exist?(generated_xcode_build_settings_path)
    raise "#{generated_xcode_build_settings_path} must exist. If you're running pod install manually, make sure flutter pub get is executed first"
  end

  File.foreach(generated_xcode_build_settings_path) do |line|
    matches = line.match(/FLUTTER_ROOT\=(.*)/)
    return matches[1].strip if matches
  end
  raise "FLUTTER_ROOT not found in #{generated_xcode_build_settings_path}. Try deleting Generated.xcconfig, then run flutter pub get"
end

require File.expand_path(File.join('packages', 'flutter_tools', 'bin', 'podhelper'), flutter_root)

flutter_ios_podfile_setup

target 'Runner' do
  use_frameworks!

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
  target 'RunnerTests' do
    inherit! :search_paths
  end
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      if config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.0
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
```

Then install pods:

```bash
cd ios
pod install
```

## Next steps

- Understand how the generated project is organized: [Project Structure](Project-Structure)
- Run the local hot-reload loop: [Development Workflow](Development-Workflow)
- Understand package/Git overrides: [Package Configuration](Package-Configuration)
- Add a custom widget: [Custom Widgets](Custom-Widgets)
- Add a custom action: [Custom Actions](Custom-Actions)
