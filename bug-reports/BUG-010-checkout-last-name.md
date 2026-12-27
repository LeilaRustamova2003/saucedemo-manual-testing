# BUG-010: Last Name-ə yazılan simvol First Name sahəsinə düşür

- Severity: Critical
- Priority: High
- Mühit: Chrome 159.0.8154.113, Windows 11 (26H2)
- İstifadəçi: problem_user

## Addımlar
1. https://www.saucedemo.com saytında problem_user ilə daxil ol
2. Səbət ikonuna klik et və "Checkout" bas
3. First Name sahəsinə mətn yaz
4. Last Name sahəsinə hərf, rəqəm və ya simvol yaz
5. Zip sahəsini doldur və "Continue" bas

## Gözlənilən nəticə
Hər sahə öz mətnini saxlayır və Overview səhifəsi açılır.

## Faktiki nəticə
Last Name sahəsi boş qalır. Yazılan simvol First Name sahəsinə düşür və əvvəlki mətni əvəz edir. Zip sahəsi normal işləyir. "Continue" növbəti səhifəyə keçmir.

## Screenshot
<img width="950" height="527" alt="image" src="https://github.com/user-attachments/assets/c1eff0f2-7b94-4aa0-94a8-f91ebe97c055" />
<img width="953" height="551" alt="image" src="https://github.com/user-attachments/assets/ad28cd25-dee7-4626-bade-7e4bbf3482e3" />
<img width="938" height="565" alt="image" src="https://github.com/user-attachments/assets/658810c9-2e10-406f-8d30-b8290f85729c" />
<img width="955" height="560" alt="image" src="https://github.com/user-attachments/assets/af326b53-b8b8-4cfa-8c77-d964bb37be37" />
