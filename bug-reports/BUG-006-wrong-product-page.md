# BUG-006: problem_user-də məhsula klik etdikdə yanlış məhsul səhifəsi açılır

- **Severity:** Critical
- **Priority:** High
- **Mühit:** Chrome 159.0.8154.113, Windows 11 (26H2)
- **İstifadəçi:** problem_user

## Addımlar (Steps to Reproduce)
1. https://www.saucedemo.com saytına daxil ol.
2. `problem_user` istifadəçi adı ilə login ol.
3. Məhsullar siyahısında istənilən məhsulun adına klik et.
4. Açılan məhsul səhifəsini yoxla.
5. "Back to products" düyməsinə bas və digər məhsullarla da təkrarla.

## Gözlənilən nəticə (Expected Result)
Kliklənən məhsulun özünə aid düzgün detallı səhifə açılmalıdır. Məhsulun adı, şəkli, təsviri və qiyməti seçilmiş məhsula uyğun olmalıdır.

## Faktiki nəticə (Actual Result)
`problem_user` hesabında 6 məhsulun heç birinə klik etdikdə düzgün məhsul səhifəsi açılmır. Əvəzində başqa məhsulun səhifəsi göstərilir və bir məhsulda "ITEM NOT FOUND" xətası çıxır.

- [Sauce Labs Backpack](https://www.saucedemo.com/inventory.html#) → Sauce Labs Fleece Jacket
- [Sauce Labs Bike Light](https://www.saucedemo.com/inventory.html#) → Sauce Labs Bolt T-Shirt
- [Sauce Labs Bolt T-Shirt](https://www.saucedemo.com/inventory.html#) → Sauce Labs Onesie
- [Sauce Labs Fleece Jacket](https://www.saucedemo.com/inventory.html#) → ITEM NOT FOUND
- [Sauce Labs Onesie](https://www.saucedemo.com/inventory.html#) → Test.allTheThings() T-Shirt (Red)
- [Test.allTheThings() T-Shirt (Red)](https://www.saucedemo.com/inventory.html#) → Sauce Labs Backpack

## Biznesə təsiri (Business Impact)
- Müştərilər seçdikləri məhsul əvəzinə başqa məhsul haqqında məlumat əldə edə bilərlər.
- Yanlış məhsul məlumatı müştərilərin alış qərarına mənfi təsir göstərə bilər.
- İstifadəçilər istədikləri məhsulu tapa bilmədikləri üçün alış prosesini tərk edə bilərlər.
- Bu problem müştəri məmnuniyyətinin azalmasına və potensial satış itkisinə səbəb ola bilər.

## Screenshot
<img width="930" height="370" alt="image" src="https://github.com/user-attachments/assets/6cfff187-a53a-40f1-a3ef-ffd58b2502f4" />
<img width="930" height="440" alt="image" src="https://github.com/user-attachments/assets/a086fa00-58ef-42a3-8e4d-e7da0217f8e3" />

<img width="933" height="312" alt="image" src="https://github.com/user-attachments/assets/b62e14d0-667e-4ea3-9286-4d4e9df3f49e" />
<img width="955" height="467" alt="image" src="https://github.com/user-attachments/assets/5178aebd-a1eb-47e5-880f-294623b4cde7" />

<img width="932" height="311" alt="image" src="https://github.com/user-attachments/assets/01cf3537-0b34-427f-81ad-547f4e718ac6" />
<img width="956" height="497" alt="image" src="https://github.com/user-attachments/assets/95e2feaf-48d3-4fd3-a9d6-980927592bbf" />

<img width="956" height="327" alt="image" src="https://github.com/user-attachments/assets/f2cea072-3870-49b4-be86-57a8dcb25e68" />
<img width="960" height="345" alt="image" src="https://github.com/user-attachments/assets/bbf3e59b-a3c6-4f43-bc5f-1a76d3de8036" />

<img width="931" height="316" alt="image" src="https://github.com/user-attachments/assets/5635938d-f27d-4f5e-af63-c963f2d06c1a" />
<img width="928" height="458" alt="image" src="https://github.com/user-attachments/assets/ed2dcbc7-4dda-4f2c-8f6d-56b086b21db1" />

<img width="932" height="320" alt="image" src="https://github.com/user-attachments/assets/717ddddd-3872-4bca-b357-015e6e2e4934" />
<img width="928" height="442" alt="image" src="https://github.com/user-attachments/assets/05869873-a3c3-4fa7-8a32-2cf1d90c3d80" />
