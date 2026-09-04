<pre>
Fcitx
  └─ Input Method
      ├─ fcitx-keyboard-jp
      └─ mozc

IBus
  └─ Engine
      ├─ xkb系
      └─ mozc-jp

GTK
Linuxのデスクトップアプリで画面部品や入力処理を提供するGUIツールキット

アプリ
  ↓
GTK
  ↓
入力メソッド用モジュール
  ↓
Fcitx / IBus
  ↓
Mozc

アプリの
　ウィンドウ
　ボタン
　入力欄
　メニュー
　マウス操作
　キーボード入力
など・・・
</pre>

<pre>
im-config -m
使用する入力メソッドフレームワークを確認
順に「システム設定」「ユーザー設定」「現在ロケールの自動設定」などを表示

① active configuration (system)
② active configuration (user)
③ automatic configuration for current locale
④ override configuration for current locale
⑤ automatic configuration for most locales

cat ~/.xinputrc
より直接的に確認

echo "GTK_IM_MODULE=$GTK_IM_MODULE QT_IM_MODULE=$QT_IM_MODULE XMODIFIERS=$XMODIFIERS QT_IM_MODULE=$QT_IM_MODULE"
現在のセッションがどちらを使用する設定か確認

ps -ef | grep -E '[f]citx|[i]bus|[m]ozc'
起動状況確認
</pre>

<pre>
gsettings get org.gnome.desktop.input-sources sources
GNOMEに登録されている入力ソース
</pre>

<pre>
Fcitxデーモン
    │
    ├─ アプリAのInput Context
    │      └─ ACTIVE
    │
    └─ アプリBのInput Context
           └─ CLOSED

fcitx-remote
0 = Closed
    ↓
    現在フォーカスしているアプリについて、有効なFcitx Input Contextがない
    FcitxのInput Contextが「閉じた状態」

1 = Inactive
    ↓
    FcitxのInput Contextは存在している
    しかし入力メソッドは非アクティブ
    ＝ Fcitxによる日本語入力はOFF

2 = Active
    ↓
    FcitxのInput Contextが存在していて、
    入力メソッドがアクティブ
    ＝ Fcitxによる日本語入力がON

dbus-send --session --print-reply=literal --dest=org.fcitx.Fcitx /inputmethod org.fcitx.Fcitx.InputMethod.GetCurrentIM && echo ""
Fcitxが現在どの入力メソッドを選んでいるか確認

fcitx-diagnose
総合診断
</pre>

<pre>
pgrep -a ibus-daemon
IBusが起動しているか確認

ibus engine
IBusエンジンを表示
</pre>

<pre>
★Fcitx／IBus 入力状態監視
while true; do printf '%s  FCITX=' "$(date '+%H:%M:%S')"; fcitx-remote 2>/dev/null | tr -d '\n'; printf '  FIM='; dbus-send --session --print-reply=literal --dest=org.fcitx.Fcitx /inputmethod org.fcitx.Fcitx.InputMethod.GetCurrentIM 2>/dev/null | xargs; printf '  IBUS='; ibus engine 2>/dev/null | tr -d '\n'; echo; sleep 1; done | tee /tmp/im-monitor.log


★ChromeがロードしているIMモジュール確認
for p in $(pgrep -f '/opt/google/chrome/chrome|google-chrome'); do x=$(grep -Eo '/[^ ]*/libim-(fcitx5|ibus)[^ ]*\.so' /proc/$p/maps 2>/dev/null | sort -u); [ -n "$x" ] && { echo "PID=$p"; echo "$x"; }; done


★Fcitx D-Bus／Portal・関連プロセス・パッケージ確認
echo '=== FCITX4 ==='; dbus-send --session --dest=org.freedesktop.DBus --print-reply=literal /org/freedesktop/DBus org.freedesktop.DBus.NameHasOwner string:org.fcitx.Fcitx; echo '=== FCITX5 ==='; dbus-send --session --dest=org.freedesktop.DBus --print-reply=literal /org/freedesktop/DBus org.freedesktop.DBus.NameHasOwner string:org.fcitx.Fcitx5; echo '=== FCITX PORTAL ==='; dbus-send --session --dest=org.freedesktop.DBus --print-reply=literal /org/freedesktop/DBus org.freedesktop.DBus.NameHasOwner string:org.freedesktop.portal.Fcitx; echo '=== PROCESS ==='; ps -ef | grep -E '[f]citx|[i]bus'; echo '=== PACKAGE ==='; dpkg -l fcitx-module-dbus fcitx5-frontend-gtk4 2>/dev/null | grep '^ii'


★Fcitx互換PortalへのD-Bus通信監視
dbus-monitor --session "type='method_call',destination='org.freedesktop.portal.Fcitx'" | tee /tmp/fcitx-portal-monitor.log


★Fcitx互換Portal監視ログ確認
cat /tmp/fcitx-portal-monitor.log


★Chrome実行環境確認（セッション・GTK・IM環境・起動オプション）
p=$(pgrep -o -f '^/opt/google/chrome/chrome( |$)'); echo "PID=$p"; echo "SESSION=$XDG_SESSION_TYPE"; echo '=== GTK ==='; grep -Eo '/[^ ]*/libgtk-(3\.so\.0|4\.so\.1)' /proc/$p/maps 2>/dev/null | sort -u; echo '=== DISPLAY ==='; tr '\0' '\n' < /proc/$p/environ | grep -E '^(DISPLAY|WAYLAND_DISPLAY|GTK_IM_MODULE)='; echo '=== CMDLINE ==='; tr '\0' ' ' < /proc/$p/cmdline; echo


★GNOMEのGTK既定IMモジュール設定確認
gsettings get org.gnome.desktop.interface gtk-im-module


★GNOMEに登録されている入力ソース確認
gsettings get org.gnome.desktop.input-sources sources


★Fcitx Input Context状態確認
# 0 = Closed
# 1 = Inactive
# 2 = Active
fcitx-remote


★Fcitxで現在選択されているInput Method確認
dbus-send --session --print-reply=literal --dest=org.fcitx.Fcitx /inputmethod org.fcitx.Fcitx.InputMethod.GetCurrentIM && echo ""


★IBusで現在選択されているEngine確認
ibus engine


★Fcitx／IBus／Mozc関連プロセス確認
ps -ef | grep -E '[f]citx|[i]bus|[m]ozc'


★im-config設定確認
im-config -m


★ユーザーの入力メソッド設定確認
cat ~/.xinputrc


★X11／XWaylandウィンドウ属性確認
xprop


★ChromeをX11/XWayland + Fcitxで起動
GTK_IM_MODULE=fcitx google-chrome-stable --ozone-platform=x11


★Chromeプロセス確認
pgrep -a -f '^/opt/google/chrome/chrome( |$)'


# ★WebORCA用Chromeランチャー作成準備
mkdir -p ~/.local/share/applications && cp /usr/share/applications/google-chrome.desktop ~/.local/share/applications/


★WebORCA用Chromeランチャーバックアップ
cp ~/.local/share/applications/google-chrome.desktop ~/.local/share/applications/google-chrome.desktop.bak


★ChromeランチャーのExec設定確認
grep '^Exec=' ~/.local/share/applications/google-chrome.desktop


★WebORCA用ChromeランチャーをX11/XWayland + Fcitxに固定
sed -i 's#^Exec=/usr/bin/google-chrome-stable #Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 #' ~/.local/share/applications/google-chrome.desktop


★変更後のChromeランチャーExec設定確認
grep '^Exec=' ~/.local/share/applications/google-chrome.desktop

★コピー
grep '^Exec=' ~/.local/share/applications/google-chrome.desktop
</pre>

<pre>
Fcitx公式
Wayland上のGTK3/GTK4は GTK_IM_MODULE が未指定なら、基本的にGTKの Wayland IM経路を使用
fcitx や ibus のGTKモジュールを直接選択するとは限らない(https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland/en?utm_source=chatgpt.com)

Chromiumでは2025年4月、Wayland環境でGTK IMEを使うより Wayland text-input-v3 を使う方式を既定に変更
「WaylandではGTK IMEを既定にするのは推奨されない」と明記(https://chromium.googlesource.com/chromium/src/%2B/e48954bdc391fcba2fd20a5a40a8a16332cf1638?utm_source=chatgpt.com)

現在のChromeがWaylandネイティブ動作なら、構造はむしろこうなる可能性があり

Chrome / WebORCA
      ↓
Wayland text-input-v3
      ↓
GNOME Shell / Mutter
      ↓
IBus
      ↓
Mozc

text-input-v3
Wayland上で「アプリと入力メソッドをつなぐためのプロトコル」

Waylandの text-input-v3 公式仕様も、これは「テキスト入力欄の状態を管理し、入力メソッドからアプリへpreedit/commit文字列を渡すためのプロトコル」としている
(https://wayland.app/protocols/xx-text-input-v3?utm_source=chatgpt.com)

さらにChromiumは2025年4月からWayland環境で text-input-v3 を既定にし、
有効な場合はGTK IMEを使わない実装に変更している

Chrome
├─ GUI
│   ↓
│  GTK4
│
└─ 日本語入力
    ↓
 Wayland text-input-v3
    ↓
 GNOME/Mutter
    ↓
 IBus
    ↓
 Mozc

-----

X11/XWaylandでFcitxを使う場合

Chrome
├─ GUI
│   ↓
│  GTK4
│
└─ 日本語入力
    ↓
 GTK IM Module
    ↓
 libim-fcitx5.so
    ↓
 Fcitx
    ↓
 Mozc
</pre>