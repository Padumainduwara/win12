# Win12 Project eka gana saralata dannata de

> Me file eka hadanne DeepSeek AI eken. Siglish walin liyala.

---

## 1. Me project eka mokakda?

**Windows 12 Online** kiyana ekkai. Browser eka athule Windows 12 OS ekkata Copy/Clone ekak (eka simulation/skin ekak wage) dige run karanna hadapu web project ekak.

- Browser eken literal OS ekak waga pennanna hadapu front-end project ekak
- Windows 12 Boot process eka, Desktop eka, UI elements tika pennanna hadapu ekkai
- Pure HTML + CSS + JavaScript walin hadala - install karanna ona ne, browser eka open karanna witharai

---

## 2. Me folder eka athule thiyena files

### `index.html`
Windows12 Online kiyana redirect page ekak. Direct karanna `boot.html` ekata redirect ekak yawala. Userwa `https://win12-online.github.io/win12/boot.html` wenuwata redirect karanawa. Display eke "Windows12 Online" kiyana text ekak saha "正在跳转..." (redirecting...) kiyana message ekak pennanawa.

### `boot.html`
index.html ekama copy ekak wage. Ekaama redirect ekak. Windows 12 eke boot screen eka run karana gatta redirect ekak wage hadala.

### `desktop.html`
Ayi index.html, boot.html ekatama same ekai. Ekaema redirect ekak.

**Note:** me folder eke tiyena **main HTML files tika tinma ekama content ekai** - okkoma redirect karanawa nawa original repo ekata.

### `.gitignore`
Git walin ignore karana files list eka:
- `web.config`
- `.vscode` folder
- `.idea` folder
- `.DS_Store` (Mac file)

### `LICENSE`
**Eclipse Public License v2.0** - me project eka open source license ekak yata release karala.

### `README.md`
Me folder eka **transfer wela** kiyanne. Nawa repository eka:
\[`https://github.com/win12-online/win12`\]

> [!WARNING]
> README eke liyala: "Me repo ekata PR, issues, star, fork karanna epa - mokada danata eka nawa thanakatat transfer wela"

---

## 3. Hariyatama Project eka tiyana thana

Me folder eka **old/stale copy** ekak. Danata meka official source eka **nemei**. Actual project eka:
- **GitHub Organization:** `win12-online`
- **Repository:** `win12`
- **URL:** `https://github.com/win12-online/win12`
- **Live Site:** `https://win12-online.github.io/win12/`

---

## 4. Project eken wenne mokakda? (hariyata)

Browser eka athule Windows 12 Desktop ekak pennanna attempt ekak.

Meka karanwa:
- **Boot animation** - Windows 12 boot wena waga loading screen ekak
- **Desktop** - Taskbar ekak, Start Menu ekak, Desktop icons tika saha windows behavior pennanawa
- **UI mimic** - Actual Windows 12 design ekata same wela pennanna try karala

Me wage projects walata kiyanne "Web-based OS simulation" kiyala. Full OS ekak nemei (you can't install software etc) - but browser eken impressive visual experience ekak pennanna puluwan.

---

## 5. Mata thisara athulata deep code read karama

Me folder eka athule thiyena files tika **simple redirect pages witharai**. Hariyata project code eka me folder eke **naha** - mokada original transfer wela. E nisa direktama redirect ekata yanne:

```
index.html  ──redirect──> boot.html ──redirect──> https://win12-online.github.io/win12/boot.html
desktop.html ──redirect──> boot.html ──redirect──> https://win12-online.github.io/win12/boot.html
```

Hariyata Windows 12 simulation code eka balanna puluwan original location eken:
`https://win12-online.github.io/win12/`

---

## Ekama kiyanne (Short Summary)

| Aspect | Details |
|--------|---------|
| **Project Name** | Windows12 Online |
| **Mokakda?** | Browser eken Windows 12 simulation ekak |
| **Technology** | HTML, CSS, JavaScript (Front-end witharai) |
| **Me folder eke state** | Old/stale copy - repository transfer wela |
| **Original Location** | github.com/win12-online/win12 |
| **License** | Eclipse Public License v2.0 |
| **Purpose** | Entertainment / Educational (Windows 12 UI experience browser eken) |

---

*Me file eka haduwe DeepSeek AI eken - 2026-06-05*
