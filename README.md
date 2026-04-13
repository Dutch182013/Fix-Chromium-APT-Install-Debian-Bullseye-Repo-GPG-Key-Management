# update-chromium-ubuntu-ARM64
update chromium on ubuntu in termux for android

สรุปขั้นตอนการติดตั้ง **Chromium** บน **Ubuntu Jammy** โดยใช้คลังของ **Debian Bullseye** (เพื่อเลี่ยง Snap) ที่เราทำจนสำเร็จ มีดังนี้ครับ

---

### 1. การเตรียมระบบ (GPG & Directory)
สร้างโฟลเดอร์สำหรับเก็บกุญแจความปลอดภัย และติดตั้งเครื่องมือจัดการกุญแจ
* **สร้างโฟลเดอร์ GPG:**
    ```bash
    sudo mkdir -p ~/.gnupg
    sudo chmod 700 ~/.gnupg
    ```
* **ติดตั้ง dirmngr:** (ตัวจัดการการเชื่อมต่อ Keyserver)
    ```bash
    sudo apt-get update
    sudo apt-get install dirmngr --install-recommends
    ```

### 2. การเพิ่มกุญแจความปลอดภัย (GPG Keys)
เพิ่มกุญแจสาธารณะของ Debian เข้าไปในระบบเพื่อให้ `apt` เชื่อมต่อคลังได้อย่างปลอดภัย
* **คำสั่งเพิ่มกุญแจทั้งหมด:**
    ```bash
    sudo gpg --no-default-keyring --keyring /usr/share/keyrings/debian-archive-keyring.gpg --keyserver keyserver.ubuntu.com --recv-keys DCC9EFBF77E11517 648ACFD622F3D138 112695A0E562B32A 0E98404D386FA1D9 6ED0E7B82643E131 605C66F00D6C9793
    ```

### 3. การเพิ่มคลังซอฟต์แวร์ (Repository)
สร้างไฟล์รายชื่อแหล่งดาวน์โหลดของ Debian Bullseye
* **คำสั่งสร้างไฟล์:**
    ```bash
    echo "deb [signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] http://deb.debian.org/debian bullseye main" | sudo tee /etc/apt/sources.list.d/debian.list
    ```

### 4. การตั้งค่าลำดับความสำคัญ (Apt Pinning)
**ขั้นตอนนี้สำคัญที่สุด** เพื่อสั่งให้ระบบเลือกโหลดเฉพาะ Chromium จาก Debian แต่ยังคงใช้ซอฟต์แวร์อื่นๆ จาก Ubuntu ตามปกติ
* **สร้างไฟล์ Preferences:** `sudo nano /etc/apt/preferences.d/chromium`
* **ใส่ข้อความนี้ลงไป:**
    ```text
    Package: *
    Pin: release o=Debian
    Pin-Priority: 100

    Package: chromium*
    Pin: release o=Debian
    Pin-Priority: 700
    ```

### 5. การติดตั้ง (Installation)
อัปเดตฐานข้อมูลแพ็กเกจและเริ่มการติดตั้ง
* **คำสั่งสุดท้าย:**
    ```bash
    sudo apt update
    sudo apt install chromium
    ```

---

### 💡 สรุปทางเทคนิค (Key Insights)
* **Apt Pinning (แอพ-พิน-นิ่ง):** คือการกำหนด "คะแนน" ให้กับแหล่งซอฟต์แวร์ ถ้าเราไม่ตั้งค่านี้ Ubuntu อาจจะพยายามอัปเกรดระบบทั้งหมดให้กลายเป็น Debian ซึ่งจะทำให้ระบบพังได้
* **Release o=Debian:** เป็นการระบุที่มาของแพ็กเกจโดยอ้างอิงจากผู้ผลิต (Origin) ในที่นี้คือ Debian

ยินดีด้วยอีกครั้งครับที่ติดตั้งได้สำเร็จ! หากต้องการปรับแต่งอะไรเพิ่มเติมบอกได้เลยครับ
