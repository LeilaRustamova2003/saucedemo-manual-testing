# BUG-001: Məhsul səhifəsindən qayıtdıqda sıralama sıfırlanır

- Severity: Minor
- Priority: Low
- Mühit: Chrome 159.0.8154.113, Windows 11 (26H2)
- İstifadəçi: standard_user

## Addımlar
1. https://www.saucedemo.com saytında standard_user ilə daxil ol
2. Sıralamada "Name (Z to A)", "Price (low to high)" və ya "Price (high to low)" seç
3. İstənilən məhsulun adına klik et
4. "Back to products" düyməsini bas

## Gözlənilən nəticə
Seçilmiş sıralama qalır.

## Faktiki nəticə
Sıralama "Name (A to Z)" vəziyyətinə qayıdır.

## Screenshot
<img width="1748" height="812" alt="image" src="https://github.com/user-attachments/assets/32b98f27-3b0b-4f4e-be76-888a02f84de9" />
<img width="1756" height="816" alt="image" src="https://github.com/user-attachments/assets/6a827450-7abb-4462-a6aa-167afcde80c1" />
<img width="1737" height="827" alt="image" src="https://github.com/user-attachments/assets/84f3734f-3921-42ea-a3da-b853ea907659" />
