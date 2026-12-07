name:github/workflows/ Build APK

on:
  push:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Generate project files
        run: |
          mkdir -p CalmFeed
          cat > "CalmFeed/settings.gradle.kts" <<'CALMEOF'
          pluginManagement {
              repositories { google(); mavenCentral(); gradlePluginPortal() }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories { google(); mavenCentral() }
          }
          rootProject.name = "CalmFeed"
          include(":app")
          CALMEOF
          mkdir -p CalmFeed
          cat > "CalmFeed/build.gradle.kts" <<'CALMEOF'
          plugins {
              id("com.android.application") version "8.7.3" apply false
              id("org.jetbrains.kotlin.android") version "2.0.21" apply false
          }
          CALMEOF
          mkdir -p CalmFeed
          cat > "CalmFeed/gradle.properties" <<'CALMEOF'
          android.useAndroidX=true
          org.gradle.jvmargs=-Xmx2048m
          CALMEOF
          mkdir -p "CalmFeed/app"
          cat > "CalmFeed/app/build.gradle.kts" <<'CALMEOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }

          android {
              namespace = "com.example.calmfeed"
              compileSdk = 35

              defaultConfig {
                  applicationId = "com.example.calmfeed"
                  minSdk = 26
                  targetSdk = 35
                  versionCode = 1
                  versionName = "1.0"
              }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = "17" }
          }

          dependencies {
              implementation("androidx.core:core-ktx:1.13.1")
              implementation("androidx.appcompat:appcompat:1.7.0")
          }
          CALMEOF
          mkdir -p "CalmFeed/app/src/main"
          cat > "CalmFeed/app/src/main/AndroidManifest.xml" <<'CALMEOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.INTERNET" />

              <application
                  android:allowBackup="true"
                  android:label="Calm Feed"
                  android:theme="@style/Theme.CalmFeed">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:configChanges="orientation|screenSize|keyboardHidden"
                      android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          CALMEOF
          mkdir -p "CalmFeed/app/src/main/res/values"
          cat > "CalmFeed/app/src/main/res/values/themes.xml" <<'CALMEOF'
          <resources>
              <style name="Theme.CalmFeed" parent="Theme.AppCompat.DayNight.NoActionBar" />
          </resources>
          CALMEOF
          mkdir -p "CalmFeed/app/src/main/java/com/example/calmfeed"
          cat > "CalmFeed/app/src/main/java/com/example/calmfeed/MainActivity.kt" <<'CALMEOF'
          package com.example.calmfeed

          import android.annotation.SuppressLint
          import android.content.Intent
          import android.graphics.Bitmap
          import android.os.Bundle
          import android.view.Gravity
          import android.view.ViewGroup.LayoutParams.MATCH_PARENT
          import android.view.ViewGroup.LayoutParams.WRAP_CONTENT
          import android.webkit.CookieManager
          import android.webkit.WebChromeClient
          import android.webkit.WebResourceRequest
          import android.webkit.WebView
          import android.webkit.WebViewClient
          import android.widget.Button
          import android.widget.LinearLayout
          import androidx.activity.OnBackPressedCallback
          import androidx.appcompat.app.AppCompatActivity
          import androidx.appcompat.widget.SwitchCompat
          import androidx.core.view.ViewCompat
          import androidx.core.view.WindowInsetsCompat

          class MainActivity : AppCompatActivity() {

              private lateinit var web: WebView
              private val prefs by lazy { getSharedPreferences("calmfeed", MODE_PRIVATE) }

              // true = feed posts and the Reels tab are hidden; false = everything restored
              private var hideOn: Boolean
                  get() = prefs.getBoolean("hide", true)
                  set(v) { prefs.edit().putBoolean("hide", v).apply() }

              private fun dp(v: Int) = (v * resources.displayMetrics.density).toInt()

              @SuppressLint("SetJavaScriptEnabled")
              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)

                  web = WebView(this).apply {
                      settings.javaScriptEnabled = true
                      settings.domStorageEnabled = true
                      settings.mediaPlaybackRequiresUserGesture = false
                      settings.userAgentString = settings.userAgentString.replace("; wv", "")
                      webChromeClient = WebChromeClient()
                      webViewClient = object : WebViewClient() {
                          override fun shouldOverrideUrlLoading(v: WebView, r: WebResourceRequest): Boolean {
                              val host = r.url.host ?: return false
                              if (host.endsWith("instagram.com") || host.endsWith("facebook.com")) return false
                              try { startActivity(Intent(Intent.ACTION_VIEW, r.url)) } catch (e: Exception) {}
                              return true
                          }
                          override fun onPageStarted(v: WebView, url: String?, icon: Bitmap?) {
                              super.onPageStarted(v, url, icon); inject()
                          }
                          override fun onPageFinished(v: WebView, url: String?) {
                              super.onPageFinished(v, url); inject()
                          }
                      }
                  }
                  CookieManager.getInstance().apply {
                      setAcceptCookie(true)
                      setAcceptThirdPartyCookies(web, true)
                  }

                  val home = Button(this).apply {
                      text = "Home"
                      setOnClickListener { web.loadUrl(HOME) }
                  }
                  val messages = Button(this).apply {
                      text = "Messages"
                      setOnClickListener { web.loadUrl(HOME + "direct/inbox/") }
                  }
                  val toggle = SwitchCompat(this).apply {
                      text = "Hide feed & Reels"
                      isChecked = hideOn
                      setOnCheckedChangeListener { _, on -> hideOn = on; inject() }
                  }
                  val bar = LinearLayout(this).apply {
                      orientation = LinearLayout.HORIZONTAL
                      gravity = Gravity.CENTER_VERTICAL
                      setPadding(dp(8), dp(4), dp(8), dp(4))
                      addView(home)
                      addView(messages)
                      addView(toggle, LinearLayout.LayoutParams(0, WRAP_CONTENT, 1f).apply { marginStart = dp(8) })
                  }
                  val root = LinearLayout(this).apply {
                      orientation = LinearLayout.VERTICAL
                      addView(web, LinearLayout.LayoutParams(MATCH_PARENT, 0, 1f))
                      addView(bar, LinearLayout.LayoutParams(MATCH_PARENT, WRAP_CONTENT))
                  }
                  ViewCompat.setOnApplyWindowInsetsListener(root) { v, insets ->
                      val b = insets.getInsets(WindowInsetsCompat.Type.systemBars() or WindowInsetsCompat.Type.ime())
                      v.setPadding(b.left, b.top, b.right, b.bottom)
                      insets
                  }
                  setContentView(root)

                  onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
                      override fun handleOnBackPressed() {
                          if (web.canGoBack()) web.goBack() else finish()
                      }
                  })

                  web.loadUrl(HOME)
              }

              override fun onPause() {
                  super.onPause()
                  CookieManager.getInstance().flush()
              }

              private fun inject() {
                  web.evaluateJavascript(JS.replace("%ON%", hideOn.toString()), null)
              }

              companion object {
                  const val HOME = "https://www.instagram.com/"

                  // Hides feed posts on the home route and the Reels tab/page.
                  // Stories tray, profiles, single posts/reels (e.g. from DMs) and DMs are left alone.
                  private val JS = """
          (function () {
            var S = window.__calm = window.__calm || { on: true };
            if (!window.__calmInit) {
              window.__calmInit = true;
              var CSS =
                'html.calm-on a[href="/reels/"],html.calm-on a[href="/reels"]{display:none!important}' +
                'html.calm-on.calm-home article{display:none!important}' +
                '#calm-note{display:none}' +
                'html.calm-on.calm-home #calm-note{display:block}';
              window.__calmApply = function () {
                var d = document, h = d.documentElement;
                if (!h) return;
                if (!d.getElementById('calm-style')) {
                  var s = d.createElement('style'); s.id = 'calm-style'; s.textContent = CSS;
                  (d.head || h).appendChild(s);
                }
                if (d.body && !d.getElementById('calm-note')) {
                  var n = d.createElement('div'); n.id = 'calm-note';
                  n.textContent = 'Feed hidden. Stories, profiles and messages still work.';
                  n.style.cssText = 'position:fixed;left:0;right:0;top:45%;text-align:center;padding:0 24px;color:#8e8e8e;font:14px sans-serif;pointer-events:none;z-index:1';
                  d.body.appendChild(n);
                }
                var p = location.pathname;
                h.classList.toggle('calm-on', !!S.on);
                h.classList.toggle('calm-home', p === '/');
                if (S.on && (p === '/reels/' || p === '/reels')) location.replace('/');
              };
              if (document.documentElement) {
                new MutationObserver(function () {
                  if (window.__calmT) return;
                  window.__calmT = setTimeout(function () { window.__calmT = 0; window.__calmApply(); }, 100);
                }).observe(document.documentElement, { childList: true, subtree: true });
              }
              setInterval(function () { window.__calmApply(); }, 1000);
            }
            S.on = %ON%;
            window.__calmApply();
          })();
          """
              }
          }
          CALMEOF

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Accept Android SDK licenses
        run: yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses > /dev/null || true

      - name: Build debug APK
        working-directory: CalmFeed
        run: gradle assembleDebug --stacktrace

      - name: Publish APK as a release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh release create "apk-${{ github.run_number }}" \
            CalmFeed/app/build/outputs/apk/debug/app-debug.apk \
            --repo "${{ github.repository }}" \
            --target "${{ github.sha }}" \
            --title "Calm Feed build ${{ github.run_number }}" \
            --notes "Debug APK. Download app-debug.apk and install it."
# Stop
