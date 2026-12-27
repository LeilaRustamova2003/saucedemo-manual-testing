# BUG-002: Boş səbətlə Checkout etmək mümkündür

- Severity: Major
- Priority: High
- Mühit: Chrome 159.0.8154.113, Windows 11 (26H2)
- İstifadəçi: standard_user

## Addımlar
1. https://www.saucedemo.com saytında standard_user ilə daxil ol
2. Səbət ikonuna klik et
3. Səbətdə məhsul varsa, hamısını "Remove" et
4. "Checkout" düyməsini bas

## Gözlənilən nəticə
Checkout açılmır, səbətin boş olduğu barədə mesaj göstərilir.

## Faktiki nəticə
Boş səbətlə checkout səhifəsi açılır.

## Screenshot
<img width="943" height="407" alt="image" src="https://github.com/user-attachments/assets/c53f21e6-17c7-43eb-aef9-5cad2589ee96" />
<img width="958" height="601" alt="image" src="https://github.com/user-attachments/assets/3a780ef8-4d05-4053-87b9-6b4212a5d94e" />
