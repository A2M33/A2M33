# Amin Mohammadi

I live in Tehran and Persian is my first language. I make developer tools show Persian, Arabic and Hebrew the way you'd read them on paper.

<a href="mailto:a2m33business@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://x.com/A2M33_"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>

## xterm-addon-bidi

The terminals in VS Code, Cursor, Tabby and Hyper run on xterm.js, and xterm.js prints Persian backwards with every letter cut off from the next. The bug report has been open since 2017. My addon fixes the display without touching the terminal buffer, so copying still gives you the original text.

<table>
  <tr>
    <td align="center"><sub>xterm.js</sub></td>
    <td align="center"><sub>with xterm-addon-bidi</sub></td>
  </tr>
  <tr>
    <td><img src="assets/shots/xterm-addon-bidi-before.png" width="400" alt="Shell output in plain xterm.js: Persian letters fall apart and the words run in the wrong order"></td>
    <td><img src="assets/shots/xterm-addon-bidi-after.png" width="400" alt="The same output with the addon: joined letters, right-to-left order, and the path /var/log/app intact"></td>
  </tr>
</table>

It reorders each line with the Unicode BiDi algorithm, joins Arabic-script letters and stretches them with kashida to fill the grid, and keeps paths and URLs in one piece. The cursor, mouse and selection follow the reordered text. CI runs it against the current xterm.js and the next beta every week.

[Repository](https://github.com/A2M33/xterm-addon-bidi) · [npm](https://www.npmjs.com/package/xterm-addon-bidi) · [Proposal to xterm.js](https://github.com/xtermjs/xterm.js/issues/701#issuecomment-7549880164)

```sh
npm install xterm-addon-bidi
```

## Tech stack

<table align="center">
  <tr>
    <td align="right"><sub><b>Languages</b></sub></td>
    <td><img src="https://skillicons.dev/icons?i=python,c,cpp,js,html,css,bash,powershell" height="40" alt="Python, C, C++, JavaScript, HTML, CSS, Bash, PowerShell"></td>
  </tr>
  <tr>
    <td align="right"><sub><b>AI &amp; hardware</b></sub></td>
    <td><img src="https://skillicons.dev/icons?i=opencv,pytorch,sklearn,arduino,raspberrypi" height="40" alt="OpenCV, PyTorch, scikit-learn, Arduino, Raspberry Pi"></td>
  </tr>
  <tr>
    <td align="right"><sub><b>Tools</b></sub></td>
    <td><img src="https://skillicons.dev/icons?i=linux,ubuntu,git,github,vscode,sqlite,nodejs" height="40" alt="Linux, Ubuntu, Git, GitHub, VS Code, SQLite, Node.js"></td>
  </tr>
</table>

I speak English and I'm learning German.
