# BUG-003: Checkout sahələrində format yoxlaması yoxdur

- Severity: Major
- Priority: Medium
- Mühit: Chrome 159.0.8154.113, Windows 11 (26H2)
- İstifadəçi: standard_user

## Addımlar
1. https://www.saucedemo.com saytında standard_user ilə daxil ol
2. Səbətə məhsul əlavə et və səbəti aç
3. "Checkout" düyməsini bas
4. First Name: 123, Last Name: 123, Zip: abc yaz
5. "Continue" düyməsini bas

## Gözlənilən nəticə
Yanlış formatda olan sahələr üçün xəta mesajı çıxır və növbəti səhifə açılmır.

## Faktiki nəticə
Məlumat qəbul edilir və Overview səhifəsi açılır.

## Qeyd
Sahələrin formatı ilə bağlı rəsmi tələb yoxdur, gözlənilən nəticə ümumi validasiya təcrübəsinə əsaslanır. Zip bəzi ölkələrdə hərf ehtiva edə bilər.

## Screenshot
<img width="1913" height="833" alt="image" src="https://github.com/user-attachments/assets/cfed1f9f-1a58-4211-ab52-a960df5cc5e9" />
<img width="1915" height="857" alt="image" src="https://github.com/user-attachments/assets/c995cc87-1961-48af-ad47-2b6dbf96c408" />
