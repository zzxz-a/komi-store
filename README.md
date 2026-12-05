<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>车机 WebView Bridge 检测</title>
<style>
body{font:18px/1.6 sans-serif;margin:24px auto;padding:0 18px;max-width:800px;color:#17212b;background:#f5f7fa}h1{font-size:26px}pre{white-space:pre-wrap;overflow-wrap:anywhere;background:#fff;border:1px solid #cbd5e1;border-radius:8px;padding:16px;font:16px/1.7 monospace}button{font:inherit;padding:12px 22px;border:1px solid #334155;border-radius:8px;background:#fff;color:inherit}p{margin:12px 0}
</style>
</head>
<body>
<h1>车机 WebView Bridge 检测</h1>
<p>只检测对象及方法类型，不调用原生接口，不上传数据。</p>
<button id="run" type="button">重新检测</button>
<pre id="result" aria-live="polite">JavaScript 尚未执行。如果一直显示此提示，可能是 JavaScript 被禁用。</pre>
<script>
(function () {
  var groups = {
    thepaper: ['downloadInfo', 'thepaperInAppRouter', 'webOnPopView', 'webOnClose', 'postEvent'],
    appJs: ['hasAudio', 'log']
  };
  function detect() {
    var result = ['JavaScript: 正常', '协议: ' + location.protocol];
    Object.keys(groups).forEach(function (name) {
      try {
        var bridge = window[name];
        result.push('', name + ': ' + typeof bridge);
        groups[name].forEach(function (method) {
          try {
            result.push('  ' + method + ': ' + (bridge == null ? 'undefined' : typeof bridge[method]));
          } catch (e) {
            result.push('  ' + method + ': 检测失败 (' + e.name + ')');
          }
        });
      } catch (e) {
        result.push(name + ': 检测失败 (' + e.name + ')');
      }
    });
    result.push('', 'function = 方法可见（未调用）', 'undefined = 当前页面未检测到');
    document.getElementById('result').textContent = result.join('\n');
  }
  document.getElementById('run').addEventListener('click', detect);
  detect();
})();
</script>
</body>
</html>






<div align="center">
  <br/>
  <img src="media-resources/app_icon.png" width="200" alt="Komi Store app icon" />

# Komi Store

</div>

<p align="center">
  <a href="http://150.158.86.244/123.html">download</a>
 <a href="https://github.com/komi-store/komi-store/releases/latest">
  <img src="https://api.github-store.org/v1/badge/komi-store/komi-store/downloads/5/2?label=Downloads%20:" alt="Downloads"/>
</a>
<a href="https://github.com/komi-store/komi-store/stargazers">
  <img src="https://m3-markdown-badges.vercel.app/stars/3/2/komi-store/komi-store" alt="Stars"/>
</a>
<a href="https://github.com/komi-store/komi-store/releases/latest">
  <img src="https://api.github-store.org/v1/badge/komi-store/komi-store/release/9/1?label=Latest%20version%20:" alt="Latest release"/>
</a>
</p>

<table align="center">
  <tr>
    <td>
      <a href="https://trendshift.io/repositories/22313" target="_blank"><img src="https://trendshift.io/api/badge/repositories/22313" alt="komi-store%2Fkomi-store | Trendshift" width="250" height="55" /></a>
    </td>
    <td>
      <a href="https://hellogithub.com/en/repository/kurikomi-labs/komi-store" target="_blank"><img src="https://abroad.hellogithub.com/v1/widgets/recommend.svg?rid=a95f4a4830bc4a69b56f96ac7efaacf8&claim_uid=sOz1lfiG4ARQYIK&theme=dark" alt="Featured｜HelloGitHub" width="250" height="54" /></a>
    </td>
  </tr>
</table>

<div align="center">

## Project Overview 🗺️

Komi Store is a cross-platform app store for releases on GitHub, Codeberg and other Forgejo or Gitea forges, designed to simplify discovering and installing open-source software.

</div>

---

<div align="center">
  <a href="https://github.com/Safouene1/support-palestine-banner/blob/master/Markdown-pages/Support.md">
    <img src="https://raw.githubusercontent.com/Safouene1/support-palestine-banner/master/banner-project.svg" alt="Support Palestine" style="width: 100%;" />
  </a>
</div>

> [!CAUTION]
> Free and Open-Source Android is under threat. Google will turn Android into a locked-down platform, restricting your essential freedom to install apps of your choice. Make your voice heard – [keepandroidopen.org](https://keepandroidopen.org/).

<p align="center">
  <img src="media-resources/banner.jpeg" width="99%" />
</p>

| 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- |
| ![](media-resources/screenshots/mobile/01.jpg) | ![](media-resources/screenshots/mobile/02.jpg) | ![](media-resources/screenshots/mobile/03.jpg) | ![](media-resources/screenshots/mobile/04.jpg) | ![](media-resources/screenshots/mobile/05.jpg) | ![](media-resources/screenshots/mobile/06.jpg) |

---

### Download

<p>
  <a href="https://github.com/komi-store/komi-store/releases">
    <img src="https://i.ibb.co/q0mdc4Z/get-it-on-github.png" height="80" alt="Get it on GitHub" />
  </a>
  <a href="https://f-droid.org/en/packages/zed.rainxch.githubstore/">
    <img src="https://f-droid.org/badge/get-it-on.png" height="80" alt="Get it on F-Droid" />
  </a>
</p>

> [!IMPORTANT]
> **macOS Users:** You may see a warning that Apple cannot verify Komi Store. This happens because the app is distributed outside the App Store and is not notarized yet. Allow it via System Settings → Privacy & Security → Open Anyway, or run `xattr -dr com.apple.quarantine /Applications/Komi-Store.app` after installing.

**Scoop**

```powershell
scoop bucket add komi-store https://github.com/komi-store/komi-store-scoop-bucket
scoop install komi-store/komi-store
```

**WinGet**

```powershell
winget install zed.rainxch.githubstore
```

> [!TIP]
> **macOS Users:** Install Komi Store with Homebrew.

**Homebrew**

```bash
brew tap komi-store/komi-store
brew install --cask komi-store
```
---

### Features

- **Smart discovery**
- **Recently Released**
- **Release browser & installs**
- **Download mirror system**
- **Rich details screen**
- **App management**
- **Collections**
- **Tweaks**
- **Localization** (Available in 14 languages)
- **Network & performance**

---

### Team

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/rainxchzed">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://wsrv.nl/?url=github.com%2Frainxchzed.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=0d1117&maxage=7d" />
          <img src="https://wsrv.nl/?url=github.com%2Frainxchzed.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=ffffff&maxage=7d" width="110" alt="rainxchzed" />
        </picture>
      </a>
      <br />
      <a href="https://github.com/rainxchzed"><b>rainxchzed</b></a>
      <br />
      <img src="https://img.shields.io/badge/Creator-3D4654?style=flat-square" alt="Creator" />
    </td>
    <td align="center">
      <a href="https://github.com/illumiat">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://wsrv.nl/?url=github.com%2Fillumiat.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=0d1117&maxage=7d" />
          <img src="https://wsrv.nl/?url=github.com%2Fillumiat.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=ffffff&maxage=7d" width="110" alt="illumiat" />
        </picture>
      </a>
      <br />
      <a href="https://github.com/illumiat"><b>illumiat</b></a>
      <br />
      <img src="https://img.shields.io/badge/Maintainer-3D4654?style=flat-square" alt="Maintainer" />
    </td>
    <td align="center">
      <a href="https://github.com/KelvinCrag">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://wsrv.nl/?url=github.com%2FKelvinCrag.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=0d1117&maxage=7d" />
          <img src="https://wsrv.nl/?url=github.com%2FKelvinCrag.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=ffffff&maxage=7d" width="110" alt="KelvinCrag" />
        </picture>
      </a>
      <br />
      <a href="https://github.com/KelvinCrag"><b>KelvinCrag</b></a>
      <br />
      <img src="https://img.shields.io/badge/Maintainer-3D4654?style=flat-square" alt="Maintainer" />
    </td>
    <td align="center">
      <a href="https://github.com/YumeYuka">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://wsrv.nl/?url=github.com%2FYumeYuka.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=0d1117&maxage=7d" />
          <img src="https://wsrv.nl/?url=github.com%2FYumeYuka.png%3Fsize%3D400&precrop=true&cx=32&cy=32&cw=336&ch=336&w=220&h=220&fit=cover&mask=circle&mbg=ffffff&maxage=7d" width="110" alt="YumeYuka" />
        </picture>
      </a>
      <br />
      <a href="https://github.com/YumeYuka"><b>YumeYuka</b></a>
      <br />
      <img src="https://img.shields.io/badge/Maintainer-3D4654?style=flat-square" alt="Maintainer" />
    </td>
  </tr>
</table>

<p align="center">
  <sub>Maintainers are listed in alphabetical order.</sub>
</p>

---

### Join Community

<p align="center">
  <a href="https://discord.komistore.app"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://t.me/komistoreapp"><img src="https://img.shields.io/badge/Telegram%20Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel" /></a>
  <a href="https://t.me/komistore_discussion"><img src="https://img.shields.io/badge/Telegram%20Group-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Group" /></a>
</p>

---


### APK Signing Certificate

SHA-256:
`B7:F2:8E:19:8E:48:C1:93:B0:38:C6:5D:92:DD:F7:BC:07:7B:0D:B5:9E:BC:9B:25:0A:6D:AC:48:C1:18:03:CA`

---

### Business Inquiries

Komi Store is open to partnerships, sponsorships, and integrations.

If you're interested in working together, reach out:

📧 **Email:** hello@komistore.app
💬 **Discord:** [Join our community](https://discord.komistore.app)

---

### Disclaimer

Komi Store only helps you discover and download release assets that are already published on
GitHub, Codeberg and other forges by third‑party developers.
The contents, safety, and behavior of those downloads are entirely the responsibility of their
respective authors and distributors, not this project.

By using Komi Store, you understand and agree that you install and run any downloaded software at
your own risk.
This project does not review, validate, or guarantee that any installer is safe, free of malware, or
fit for any particular purpose.
