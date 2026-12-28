name: Crear IPA
on: [push, workflow_dispatch]
jobs:
  ipa:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Compilar
        run: |
          APP=Payload/Patineta.app
          mkdir -p $APP
          cp index.html $APP/
          if [ -f icono-1024.png ]; then sips -z 180 180 icono-1024.png --out $APP/Icon@3x.png; fi
          cat > main.swift <<'EOF'
          import UIKit
          import WebKit
          class Vista: UIViewController {
            override func viewDidLoad() {
              super.viewDidLoad()
              let c = WKWebViewConfiguration()
              c.allowsInlineMediaPlayback = true
              let w = WKWebView(frame: view.bounds, configuration: c)
              w.autoresizingMask = [.flexibleWidth, .flexibleHeight]
              w.scrollView.isScrollEnabled = false
              view.addSubview(w)
              let u = Bundle.main.url(forResource: "index", withExtension: "html")!
              w.loadFileURL(u, allowingReadAccessTo: u.deletingLastPathComponent())
            }
          }
          @objc(SceneDelegate) class SceneDelegate: UIResponder, UIWindowSceneDelegate {
            var window: UIWindow?
            func scene(_ s: UIScene, willConnectTo session: UISceneSession, options o: UIScene.ConnectionOptions) {
              guard let ws = s as? UIWindowScene else { return }
              window = UIWindow(windowScene: ws)
              window?.rootViewController = Vista()
              window?.makeKeyAndVisible()
            }
          }
          class AppDelegate: UIResponder, UIApplicationDelegate {}
          UIApplicationMain(CommandLine.argc, CommandLine.unsafeArgv, nil, NSStringFromClass(AppDelegate.self))
          EOF
          cat > $APP/Info.plist <<'EOF'
          <?xml version="1.0" encoding="UTF-8"?>
          <plist version="1.0"><dict>
          <key>CFBundleIdentifier</key><string>com.zoneskat.patineta</string>
          <key>CFBundleName</key><string>Patineta</string>
          <key>CFBundleExecutable</key><string>Patineta</string>
          <key>CFBundlePackageType</key><string>APPL</string>
          <key>CFBundleVersion</key><string>1</string>
          <key>CFBundleShortVersionString</key><string>1.0</string>
          <key>CFBundleSupportedPlatforms</key><array><string>iPhoneOS</string></array>
          <key>MinimumOSVersion</key><string>15.0</string>
          <key>UIDeviceFamily</key><array><integer>1</integer></array>
          <key>CFBundleIconFiles</key><array><string>Icon</string></array>
          <key>UILaunchScreen</key><dict/>
          <key>UIApplicationSceneManifest</key><dict>
          <key>UIApplicationSupportsMultipleScenes</key><false/>
          <key>UISceneConfigurations</key><dict><key>UIWindowSceneSessionRoleApplication</key><array><dict>
          <key>UISceneConfigurationName</key><string>Default</string>
          <key>UISceneDelegateClassName</key><string>SceneDelegate</string>
          </dict></array></dict></dict>
          </dict></plist>
          EOF
          xcrun -sdk iphoneos swiftc -target arm64-apple-ios15.0 main.swift -o $APP/Patineta
          zip -r Patineta.ipa Payload
      - uses: actions/upload-artifact@v4
        with:
          name: Patineta-IPA
          path: Patineta.ipa
