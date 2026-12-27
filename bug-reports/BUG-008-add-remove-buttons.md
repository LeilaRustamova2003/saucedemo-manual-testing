# BUG-008: "Add to cart" və "Remove" düymələri bəzi məhsullarda işləmir

- **Severity:** Critical
- **Priority:** High
- **Mühit:** Chrome 159.0.8154.113, Windows 11 (26H2)
- **İstifadəçi:** problem_user

## Addımlar (Steps to Reproduce)
1. https://www.saucedemo.com saytına daxil ol.
2. `problem_user` istifadəçi adı ilə login ol.
3. ☰ menyusundan "Reset App State" seç və səhifəni yenilə.
4. 6 məhsulun hər birində "Add to cart" düyməsini yoxla.
5. Səbətə əlavə olunan məhsullarda "Remove" düyməsini yoxla.

## Gözlənilən nəticə (Expected Result)
Bütün 6 məhsul "Add to cart" düyməsi ilə səbətə əlavə olunmalı və "Remove" düyməsi ilə səbətdən silinməlidir. Səbət ikonundakı məhsul sayı əməliyyata uyğun dəyişməlidir.

## Faktiki nəticə (Actual Result)
`problem_user` hesabında 6 məhsuldan 3-də "Remove", digər 3-də isə "Add to cart" düyməsi işləmir.

| Məhsul | Qiymət | İşləməyən düymə |
|---|---:|---|
| Sauce Labs Backpack | $29.99 | Remove |
| Sauce Labs Bike Light | $9.99 | Remove |
| Sauce Labs Bolt T-Shirt | $15.99 | Add to cart |
| Sauce Labs Fleece Jacket | $49.99 | Add to cart |
| Sauce Labs Onesie | $7.99 | Remove |
| Test.allTheThings() T-Shirt (Red) | $15.99 | Add to cart |

## Screenshot
<img width="1220" height="867" alt="image" src="https://github.com/user-attachments/assets/f8b3a709-3728-4d73-a615-fcd082b721f6" />
