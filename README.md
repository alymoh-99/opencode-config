# opencode-config

ريبو فيه إعدادات **OpenCode** الجاهزة: ملفات الـ Skills + ملف التعليمات العامة `AGENTS.md` + ملف الإعدادات `opencode.jsonc`.

الهدف من الريبو إن أي AI Agent يقدر ياخد الملفات دي ويحقنها في OpenCode عند المستخدم، بحيث:

- كل الـ Skills تكون **شغالة في كل سيشن** بشكل تلقائي.
- ملف `AGENTS.md` يتقرا **في أول كل سيشن جديدة** ويتمشي عليه.

---

## محتويات الريبو

| الملف / الفولدر | الوصف |
|---|---|
| `skills/` | 47 skill، كل skill في فولدر فيه `SKILL.md` (الوصف اللي OpenCode بيقراه) + ملفات المحتوى بتاعتها. |
| `AGENTS.md` | التعليمات العامة اللي بتتحقن في بداية كل سيشن جديدة. |
| `opencode.jsonc` | إعدادات OpenCode: الـ MCP servers + مسار الـ Skills. |

---

## الملفات دي بتروح فين؟

> المسارات تحت مكتوبة لـ Windows. على macOS / Linux استبدل `C:\Users\<USER>` بـ `~` و `\` بـ `/`.

| من الريبو | المكان على الجهاز | الوظيفة |
|---|---|---|
| `skills/` | `C:\Users\<USER>\.dsh\skills\` | كل الـ skills |
| `AGENTS.md` | `C:\Users\<USER>\.config\opencode\AGENTS.md` | التعليمات العامة (تتقرا أول كل سيشن) |
| `opencode.jsonc` | `C:\Users\<USER>\.config\opencode\opencode.jsonc` | الإعدادات + مسار الـ skills |

مسار الـ skills متسجل في `opencode.jsonc` في السطر ده:

```json
"skills": ["C:/Users/<USER>/.dsh/skills"]
```

---

## تعليمات للـ AI Agent (اعمل الخطوات دي بالترتيب)

### 1) اعرف نظام التشغيل ومسار المستخدم

- **Windows:** `$HOME` = `C:\Users\<USER>`
  - الإعدادات: `%USERPROFILE%\.config\opencode\`
- **macOS / Linux:** `$HOME` = `/home/<USER>` أو `/Users/<USER>`
  - الإعدادات: `~/.config/opencode/`

### 2) انسخ ملفات الـ Skills

انسخ فولدر `skills/` بالكامل (بكل الفولدرات الفرعية، عددها 47) إلى:

```
~/.dsh/skills/
```

- لو المسار موجود قبلاً: **خد نسخة احتياطية أولاً** (مثلاً `skills.bak`) وبعدين استبدل.
- تأكد إن كل فولدر skill جواه ملف `SKILL.md`.

### 3) انسخ ملف `AGENTS.md`

```
~/.config/opencode/AGENTS.md
```

- ده الملف اللي OpenCode بيقراه ويحقنه **في بداية كل سيشن جديدة**، فمش محتاج أي تسجيل يدوي.
- لو فيه `AGENTS.md` قديم: خد نسخة احتياطية منه الأول، وبعدين استبدله.

### 4) ادمج `opencode.jsonc` (مهم: دمج مش استبدال أعمى)

- لو مفيش ملف إعدادات موجود: انسخ `opencode.jsonc` زي ما هو إلى:
  ```
  ~/.config/opencode/opencode.jsonc
  ```
- لو فيه ملف موجود عند المستخدم:
  1. خد نسخة احتياطية منه (مثلاً `opencode.jsonc.bak`).
  2. افتح الاتنين وادمج:
     - حافظ على الـ MCP servers اللي عند المستخدم.
     - ضيف أي MCP server من الريبو مش موجود عنده.
     - **اضبط مسار الـ skills** على مسار المستخدم الفعلي:
       ```json
       "skills": ["<HOME>/.dsh/skills"]
       ```
       (استخدم `/` مش `\` في المسار، ومتسيبش اسم مستخدم غلط زي `MEXICAN`).
- الملف ده مافيهوش أي توكنات أو كلمات سر؛ `GITHUB_PERSONAL_ACCESS_TOKEN` بيتقرا من Environment Variable على جهاز المستخدم.

### 5) اتأكد إن كل حاجة في مكانها

- [ ] `~/.dsh/skills/` فيها 47 فولدر وكل واحد فيهم `SKILL.md`.
- [ ] `~/.config/opencode/AGENTS.md` موجود.
- [ ] `~/.config/opencode/opencode.jsonc` فيه `"skills"` بنفس مسار `~/.dsh/skills`.
- [ ] `opencode.jsonc` صالح كـ JSONC (مفيش comma زيادة ولا أقواس ناقصة).
- [ ] أقفل وافتح OpenCode من جديد (Restart) عشان الإعدادات تتقرا.

### 6) إزاي تتأكد إنها شغالة؟

- في أول سيشن جديدة، الـ Agent لازم يشوف محتوى `AGENTS.md` متحقن في التعليمات (Instructions from: `.../.config/opencode/AGENTS.md`).
- كتالوج الـ skills لازم يظهر فيه الـ 47 skills، والـ Agent يقدر يستدعي أي skill بالأمر `skill` بالاسم بتاعه.

---

## إزاي بيشتغل النظام ده؟

1. **`AGENTS.md`**: OpenCode بيقرا الملف العام `~/.config/opencode/AGENTS.md` أول ما السيشن الجديدة تبدأ ويحقنه في التعليمات تلقائياً — **مفيش أي إعداد إضافي مطلوب**.
2. **`skills/`**: OpenCode بيقرا المسار المكتوب في `"skills"` جوه `opencode.jsonc`، وبيعمل كتالوج أوتوماتيك من الـ `SKILL.md` اللي جوه كل فولدر (اسم الـ skill + وصفه). لما الـ Agent يحتاج skill، بيحمّل محتواها وقتها بس.
3. **`opencode.jsonc`**: ملف الإعدادات الرئيسي (مكان الـ skills + الـ MCP servers).

> ملاحظة: عشان تضيف أو تعدّل skill، عدّل الفولدر بتاعها أو ضيف فولدر جديد جواه `SKILL.md` — مفيش "ملف واحد" فيه كل الـ skills.

---

## فروقات مهمة

- `skills/humanizer-28-humanizer/` في الأصل كان فيه فولدر `.git` جوه (نسخة من ريبو تاني)، اتشال من الريبو ده عشان الملفات ترفع عادية مش كـ submodule. باقي الملفات كلها موجودة.
- `skills/` حجمها حوالي **119 ميجا** (~16,400 ملف)، وأكبر ملف فيها 9.5 ميجا — فمفيش أي ملف بيعدي حدود GitHub.

## ترخيص

الـ skills محتواها من مصادرها الأصلية وكل فولدر فيه ملف الترخيص/المصدر بتاعه (`LICENSE` / `SOURCE.md`) لو موجود.
