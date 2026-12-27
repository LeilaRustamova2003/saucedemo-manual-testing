# BUG-004: standard_user-in səbəti problem_user-ə görünür

- Severity: Major
- Priority: Medium
- Mühit: Chrome 159.0.8154.113, Windows 11 (26H2)
- İstifadəçilər: standard_user, problem_user

## Addımlar
1. https://www.saucedemo.com saytında standard_user ilə daxil ol
2. Səbətə məhsul əlavə et
3. ☰ menyusundan "Logout" et
4. Eyni brauzerdə problem_user ilə daxil ol
5. Səbət ikonuna klik et

## Gözlənilən nəticə
problem_user yalnız özünün əlavə etdiyi məhsulları görür.

## Faktiki nəticə
standard_user-in əlavə etdiyi məhsul problem_user-in səbətində görünür.

## Screenshot
<img width="1677" height="923" alt="image" src="https://github.com/user-attachments/assets/2b766c39-920b-4b5c-8e3a-42a953a5d092" />
<img width="1326" height="766" alt="image" src="https://github.com/user-attachments/assets/8f6ef398-6c98-402e-9d0e-70084d9f91a8" />
<img width="1712" height="478" alt="image" src="https://github.com/user-attachments/assets/d5259417-e944-42d7-bd67-8a9c70e56a7b" />
<img width="1715" height="860" alt="image" src="https://github.com/user-attachments/assets/aa976dcb-b6d1-40f7-a93d-d36262d3571b" />
