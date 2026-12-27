# BUG-007: ITEM NOT FOUND səhifəsində it şəkli göstərilir

- **Severity:** Major
- **Priority:** High
- **Mühit:** Chrome 159.0.8154.113, Windows 11 (26H2)
- **İstifadəçi:** problem_user

## Addımlar
1. https://www.saucedemo.com saytına daxil ol.
2. `problem_user` istifadəçi adı ilə login ol.
3. Məhsullar siyahısında "Sauce Labs Fleece Jacket" məhsuluna klik et.
4. Açılan səhifəni yoxla.

## Gözlənilən nəticə
Məhsulun düzgün detallı səhifəsi açılmalı və ona uyğun şəkil göstərilməlidir.

## Faktiki nəticə
Məhsula klik etdikdə "ITEM NOT FOUND" mesajı göstərilir. Səhifədə məhsul şəkli əvəzinə it şəkli görünür.

## Screenshot
<img width="956" height="327" alt="image" src="https://github.com/user-attachments/assets/e01e18a1-15ed-49cf-ad77-82c2a752d6b2" />
<img width="960" height="345" alt="image" src="https://github.com/user-attachments/assets/da313c20-c3f1-4a22-bfda-b3c061bfe70a" />
