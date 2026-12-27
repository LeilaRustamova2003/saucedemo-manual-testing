# BUG-009: problem_user hesabında bütün sıralama variantları işləmir

- **Severity:** Major
- **Priority:** Medium
- **Mühit:** Chrome 159.0.8154.113, Windows 11 (26H2)
- **İstifadəçi:** problem_user

## Addımlar (Steps to Reproduce)
1. https://www.saucedemo.com saytına daxil ol.
2. `problem_user` istifadəçi adı ilə login ol.
3. Sıralama menyusunu aç.
4. Aşağıdakı 4 variantın hər birini ayrı-ayrılıqda seç və məhsulların sırasını yoxla:
   - Name (A to Z)
   - Name (Z to A)
   - Price (low to high)
   - Price (high to low)

## Gözlənilən nəticə (Expected Result)
Məhsullar seçilmiş sıralama variantına uyğun olaraq düzgün sıralanmalıdır.

## Faktiki nəticə (Actual Result)
`problem_user` hesabında 4 sıralama variantının heç biri işləmir. Variant seçildikdə məhsulların siyahıdakı sırası dəyişmir.

## Screenshot
<img width="1705" height="858" alt="image" src="https://github.com/user-attachments/assets/99ae5f17-6478-4e8e-a749-c320219083d5" />
<img width="1676" height="862" alt="image" src="https://github.com/user-attachments/assets/c6637ffc-5dd6-4b1e-9ea8-e751cc8c0c3b" />
<img width="1700" height="858" alt="image" src="https://github.com/user-attachments/assets/c31fce16-5dac-483f-b6e3-4398d56dd775" />
