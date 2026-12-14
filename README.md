::: {align="center"}
# 🐝 Pyrube

### کتابخانهٔ پایتون برای ساخت ربات‌های روبیکا

**Async · ساده · قابل توسعه**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Async](https://img.shields.io/badge/Async-Supported-7C3AED?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Rubika-EC4899?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge)
:::

------------------------------------------------------------------------

## ✨ معرفی

**Pyrube** کتابخانه‌ای پایتونی برای ساخت ربات‌های روبیکا است. این پروژه
ابزارهایی برای ارسال پیام، مدیریت رویدادها، فیلترکردن پیام‌ها و دریافت
به‌روزرسانی‌ها فراهم می‌کند.

> وضعیت پروژه: در حال توسعه؛ پیش از استفادهٔ جدی، قابلیت‌ها را با API
> واقعی روبیکا آزمایش کنید.

## 🌟 قابلیت‌ها

-   ⚡ پشتیبانی از `asyncio`
-   💬 ارسال، ویرایش و حذف پیام
-   🔁 انتقال پیام
-   🎯 ثبت و حذف Handler
-   🧩 فیلترهای قابل ترکیب
-   📡 دریافت پیوستهٔ به‌روزرسانی‌ها
-   🛡️ خطاهای مشخص برای مشکلات API و شبکه
-   📚 راهنمای فارسی و نمونه‌کد

## 📦 نصب

اگر بسته در PyPI منتشر شده است:

``` bash
pip install pyrube
```

یا پس از بارگذاری پروژه در GitHub، با جایگزین‌کردن `USERNAME` با نام
کاربری خود:

``` bash
pip install git+https://github.com/USERNAME/Pyrube.git
```

## 🚀 شروع سریع

``` python
import asyncio
from pyrube import Client, filters

bot = Client("YOUR_BOT_TOKEN")


async def handler(client, message):
    if message.text == "سلام":
        await client.send_message(
            message.chat_id,
            "سلام! 🐝"
        )


bot.add_handler(handler, filters.client)


async def main():
    await bot.start()


asyncio.run(main())
```

توکن واقعی ربات را جایگزین `YOUR_BOT_TOKEN` کنید. **توکن را در مخزن
عمومی یا کد منتشرشده قرار ندهید.**

## 🧰 متدهای اصلی

  متد                     کاربرد
  ----------------------- ----------------------
  `send_message()`        ارسال پیام
  `edit_message_text()`   ویرایش متن پیام
  `delete_message()`      حذف پیام
  `forward_message()`     انتقال پیام
  `get_me()`              دریافت اطلاعات ربات
  `get_updates()`         دریافت به‌روزرسانی‌ها
  `get_chat()`            دریافت اطلاعات چت
  `add_handler()`         ثبت Handler
  `remove_handler()`      حذف Handler
  `start()`               شروع دریافت رویدادها
  `stop()`                توقف دریافت رویدادها
  `api_call()`            فراخوانی متد API

## 📖 مستندات

-   راهنمای آموزشی HTML: پوشهٔ `docs/`
-   مرجع متدها: فایل `mothed.php`
-   آزمون‌ها: پوشهٔ `tests/`

### انتشار راهنما با GitHub Pages

1.  مخزن را در GitHub باز کنید.
2.  وارد **Settings → Pages** شوید.
3.  در بخش **Build and deployment**، گزینهٔ **Deploy from a branch** را
    انتخاب کنید.
4.  Branch را روی `main` و پوشه را روی `/docs` قرار دهید.
5.  ذخیره کنید و منتظر انتشار سایت بمانید.

**توجه:** GitHub Pages فایل‌های PHP را اجرا نمی‌کند. برای اجرای
`mothed.php` به میزبانی دارای PHP نیاز دارید؛ نسخهٔ HTML داخل `docs/`
برای GitHub Pages است.

## 🧪 اجرای آزمون‌ها

``` bash
pip install pytest
pytest -q
```

## 📁 ساختار پروژه

``` text
Pyrube/
├── pyrube/
│   ├── __init__.py
│   ├── client.py
│   ├── types.py
│   ├── filters.py
│   └── errors.py
├── tests/
├── docs/
│   └── index.html
├── mothed.php
├── README.md
├── pyproject.toml
├── MANIFEST.in
└── LICENSE
```

## 🤝 مشارکت

برای مشارکت در توسعه:

1.  مخزن را Fork کنید.
2.  یک Branch جداگانه بسازید.
3.  تغییرات را آزمایش کنید.
4.  Pull Request ارسال کنید.

برای گزارش باگ، نسخهٔ پایتون، مراحل بازتولید خطا و پیام خطا را بنویسید.
از ارسال توکن یا اطلاعات خصوصی خودداری کنید.

## 📄 مجوز

مجوز پروژه در فایل `LICENSE` قرار دارد.

------------------------------------------------------------------------

::: {align="center"}
**🐝 Pyrube --- ساده‌تر کدنویسی کن!**
:::
