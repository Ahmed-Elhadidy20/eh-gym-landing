# eh-gym-landing — صفحة هبوط نظام إدارة الجيم

صفحة تسويقية عربية (RTL) لنظام إدارة الجيم، مع فيديو شرح من شاشات النظام الحقيقية.

- الموقع اللايف: https://eh-gym-landing.pages.dev
- نظام الجيم نفسه: https://eh-gym-system.pages.dev
- سياسة الخصوصية: https://eh-gym-landing.pages.dev/privacy
- الاستضافة: Cloudflare Pages (project: eh-gym-landing)

## الملفات
- `index.html` — الصفحة الرئيسية (HTML/CSS/JS بدون build).
- `privacy.html` — سياسة الخصوصية (مطلوبة لشاشة موافقة Google OAuth).
- `assets/` — الفيديو، الصور، الخط، والأيقونة.

## النشر
```bash
CLOUDFLARE_API_TOKEN=... CLOUDFLARE_ACCOUNT_ID=... \
  npx wrangler pages deploy . --project-name eh-gym-landing --branch main
```
