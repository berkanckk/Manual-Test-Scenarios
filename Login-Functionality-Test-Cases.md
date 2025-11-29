#  Test Scenario: E-Commerce Login Functionality

**Module:** User Authentication  
**Created By:** Berkan  
**Tools Used:** Manual Testing, Chrome Browser  

---

###  Test Case List

| TC ID | Test Case Description | Pre-Conditions | Test Steps | Test Data | Expected Result | Priority |
|-------|-----------------------|----------------|------------|-----------|-----------------|----------|
| **TC01** | **Verify Valid Login** (Başarılı Giriş) | User is on Login Page | 1. Enter valid email<br>2. Enter valid password<br>3. Click Login | User: `user@test.com`<br>Pass: `123456` | User is redirected to Homepage. | High |
| **TC02** | **Verify Invalid Password** (Hatalı Şifre) | User is on Login Page | 1. Enter valid email<br>2. Enter invalid password<br>3. Click Login | User: `user@test.com`<br>Pass: `wrongpass` | Error message: *"Invalid email or password"* is displayed. | High |
| **TC03** | **Verify Empty Fields** (Boş Alan Kontrolü) | User is on Login Page | 1. Leave email empty<br>2. Leave password empty<br>3. Click Login | Email: `[Blank]`<br>Pass: `[Blank]` | Warning: *"Fields cannot be empty"* is displayed. | Medium |
| **TC04** | **SQL Injection Attempt** (Güvenlik Testi) | User is on Login Page | 1. Enter SQL query in email field<br>2. Enter random password<br>3. Click Login | User: `' OR 1=1 --`<br>Pass: `123` | Login is blocked, generic error message displayed. | Critical |
| **TC05** | **Verify 'Forgot Password' Link** | User is on Login Page | 1. Click 'Forgot Password' link | N/A | User is redirected to Password Recovery page. | Low |

---

###  Test Execution Summary
* **Total Cases:** 5
* **Pass:** 4
* **Fail:** 0
* **Pending:** 1 (TC05 - Recovery page under maintenance)
