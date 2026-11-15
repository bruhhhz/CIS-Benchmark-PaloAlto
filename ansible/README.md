# Module Tích Hợp Ansible - Quản Trị Đa Thiết Bị (Multi-Device Management)

## 1. Giới thiệu tổng quan

Thư mục `ansible/` cung cấp khả năng mở rộng quy mô quản trị cho toàn bộ hệ thống đánh giá và khắc phục cấu hình bảo mật tường lửa Palo Alto Networks theo chuẩn **CIS Benchmark v1.2.0**.

Module này giải quyết bài toán:
* **Tự động hóa trên nhiều thiết bị cùng lúc (Multi-Node Concurrency):** Quản trị đồng thời cả hai node tường lửa `PA-CIS-01` (`10.0.10.11`) và `PA-CIS-02` (`10.0.10.12`) trong cụm High Availability.
* **Mô hình kiến trúc Hybrid:**
  * **Python Core:** Đảm nhận vai trò Kiểm toán chuyên sâu (Deep Audit), phân tích cú pháp XPath XML 41 controls và sinh báo cáo trực quan HTML/JSON.
  * **Ansible Orchestrator:** Đảm nhận vai trò Điều phối hàng loạt (Fleet Orchestration), quản lý danh mục thiết bị (Inventory), sao lưu tự động (Fleet Backup) và khắc phục đồng loạt (Policy-as-Code Hardening).

---

## 2. Cấu trúc thư mục

```text
ansible/
├── ansible.cfg                    # Cấu hình tối ưu (tắt host key checking, forks = 5)
├── inventory.yaml                 # Khai báo danh mục tường lửa PA-CIS-01 và PA-CIS-02
├── group_vars/
│   └── all.yaml                   # Quản lý tập trung toàn bộ biến Policy-as-Code (Banner, Timeout, Syslog...)
├── requirements.yaml              # Khai báo các collection phụ trợ
├── playbooks/
│   ├── 01_fleet_hardening.yaml    # Khắc phục đồng loạt baseline CIS an toàn qua PAN-OS XML API
│   ├── 02_fleet_audit.yaml        # Điều phối kịch bản Python quét đánh giá toàn bộ cụm tường lửa
│   ├── 03_verify_connectivity.yaml# Kiểm tra kết nối mạng và xác thực API Key trên tất cả các node
│   └── 04_fleet_backup.yaml       # Tự động sao lưu Running Configuration về trạm Bastion
├── backups/                       # Thư mục lưu trữ tự động các snapshot XML của toàn cụm
└── README.md                      # Hướng dẫn chi tiết
```

---

## 3. Hướng dẫn cài đặt trên máy VM-LINUX-BASTION

Trên máy chủ quản trị `VM-LINUX-BASTION` (`10.0.10.20`), mở terminal và thực hiện:

### Bước 1: Kích hoạt môi trường ảo Python
```bash
cd ~/CIS-Benchmark-PaloAlto
source .venv/bin/activate
```

### Bước 2: Cài đặt Ansible
```bash
pip install ansible
```

### Bước 3: Di chuyển vào thư mục ansible
```bash
cd ansible
```

---

## 4. Các lệnh thực thi Playbook

### 1. Kiểm tra kết nối tới tất cả tường lửa (Playbook 03)
Lệnh này kiểm tra thông mạng port 443, tạo API Key và lấy thông tin phiên bản PAN-OS của từng thiết bị:
```bash
ansible-playbook playbooks/03_verify_connectivity.yaml
```

### 2. Tự động sao lưu cấu hình toàn bộ cụm Firewall (Playbook 04)
Lệnh này tự động kéo toàn bộ tệp Running Configuration dạng XML từ các firewall về lưu trữ tại `ansible/backups/`:
```bash
ansible-playbook playbooks/04_fleet_backup.yaml
```

### 3. Khắc phục cấu hình hàng loạt cho toàn bộ cụm Firewall (Playbook 01)
Lệnh này tự động nạp các tham số an toàn từ `group_vars/all.yaml` và đẩy đồng thời các cấu hình CIS baseline an toàn (Banner 1.1.2, High DP Load 1.1.3, Disable HTTP/Telnet 1.2.3, Password Complexity 1.3.1, Password Length 1.3.2, Idle Timeout 1.4.1, Lockout 1.4.2 và 1.4.3) xuống cả hai firewall song song:
```bash
ansible-playbook playbooks/01_fleet_hardening.yaml
```

### 4. Quét kiểm toán toàn bộ hệ thống bằng Python Engine (Playbook 02)
Lệnh này điều phối script Python `main.py` chạy qua tất cả các IP trong `inventory.yaml` và xuất báo cáo nghiệm thu 41 controls:
```bash
ansible-playbook playbooks/02_fleet_audit.yaml
```

---

## 5. Giá trị học thuật đối với môn học NT542

* Chứng minh sự kết hợp hoàn hảo giữa lập trình kịch bản Python nâng cao và công cụ quản trị cấu hình tiêu chuẩn công nghiệp Ansible.
* Bao trùm đầy đủ 4 nghiệp vụ kinh điển của Network Automation:
  1. **Connectivity Check & Inventory Fact Gathering** (`03_verify`)
  2. **Automated Configuration Backup** (`04_backup`)
  3. **Policy-as-Code Baseline Hardening** (`01_hardening`)
  4. **Multi-Node Compliance Auditing** (`02_audit`)
* Đáp ứng trọn vẹn yêu cầu quản trị hạ tầng mạng quy mô lớn (Enterprise Scale), sẵn sàng mở rộng từ 2 thiết bị lab lên hàng trăm thiết bị trong thực tế chỉ bằng việc khai báo thêm IP vào tệp `inventory.yaml`.
