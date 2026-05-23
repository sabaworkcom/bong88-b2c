# B2C System Feature Specifications Wiki

Chào mừng bạn đến với Repository lưu trữ tài liệu đặc tả thiết kế tính năng (Specifications Wiki) cho hệ thống **B2C (Business-to-Consumer)** và **Affiliate (Đại lý)**. 

Repository này tập hợp toàn bộ các tài liệu HTML chi tiết, chứa đựng các sơ đồ luồng (workflows), thiết kế giao diện (mockups), quy tắc nghiệp vụ (business rules) và logic tính toán cho các phân hệ cốt lõi của hệ thống.

---

## 📌 Tổng quan Hệ thống B2C

Hệ thống B2C tập trung mạnh mẽ vào giải pháp **Affiliate (Đại lý đa cấp)**, quản trị người dùng, quản lý tiếp thị (marketing), phân tích hiệu năng sản phẩm và đối soát tài chính (Win/Loss Analysis). Mục tiêu chính là cung cấp công cụ tối ưu cho các cấp Đại lý (Affiliate, Sub-Affiliate) và Quản trị viên (Admin) để theo dõi, tối ưu hóa doanh thu và phân tích hiệu quả vận hành.

---

## 📂 Cấu trúc Thư mục

```text
.
├── B2C/                  # Thư mục chứa toàn bộ các file đặc tả (.html) chi tiết
├── assets/               # Thư mục chứa các hình ảnh, sơ đồ và tài nguyên đồ họa đi kèm
├── files/                # Thư mục lưu trữ các tệp tài liệu bổ trợ
├── rich_files/           # Thư mục chứa tài nguyên định dạng và giao diện mở rộng
├── index.html            # Trang cổng thông tin (Portal Index) để duyệt nhanh các tài liệu
└── README.md             # Tài liệu hướng dẫn này
```

> [!TIP]
> Bạn có thể mở trực tiếp file [index.html](index.html) bằng trình duyệt web để có một giao diện danh mục trực quan, dễ dàng click và chuyển hướng đến từng tài liệu đặc tả trong thư mục `B2C/`.

---

## 🛠️ Phân loại & Chi tiết các Nhóm Đặc tả (Specifications)

Dưới đây là danh sách các tài liệu đặc tả cốt lõi trong thư mục [B2C](B2C/), được phân loại theo các nhóm nghiệp vụ chính:

### 1. Quản lý Đại lý & Tên miền (Affiliate & Domain Management)
Nhóm này bao gồm các tính năng hỗ trợ tạo dựng, phân cấp và cấu hình môi trường hoạt động cho Đại lý.
* **Đại lý đa cấp (Multi-Tiers Affiliate):** Đặc tả hệ thống phân quyền Admin và hiển thị trên Site Đại lý.
  * [Multi Tiers Affiliate Admin](B2C/202003-_Multi_Tiers_Affiliate_N8B_&_N8G_Affiliate_Admin.html)
  * [Multi Tiers Affiliate Site](B2C/202003-_Multi_Tiers_Affiliate_N8B_&_N8G_Affiliate_Site.html)
  * [Nova Cash Affiliate](B2C/Nova_Cash_Affiliate.html) | [YashBet Affiliate](B2C/Jan2024_YashBet_Affiliate_Site.html)
* **Quản lý Tên miền & Đường dẫn Đăng ký:**
  * [New Manage Sub-Affiliate Domain](B2C/202009-_New_Manage_Sub-Affiliate_Domain.html) *(Quản lý tên miền của đại lý cấp dưới)*
  * [Manage Domain Group](B2C/202112_-_Manage_Domain_Group.html) | [Manage Signup URL](B2C/202112_-_Manage_Signup_URL.html)
  * [Manage Source Type](B2C/202112_-_Manage_Source_Type.html)
* **Đình chỉ & Điều chỉnh Trạng thái:**
  * [Suspension Sub-affiliate Downline](B2C/202003-_Suspension_Sub-affiliate_downline.html)
  * [Change Status for Affiliate](B2C/202101-_Change_Status_for_affiliate.html)
  * [Separate Status & Details Edit Permissions](B2C/2024Aug-separate_the_permission_edit_affiliate_status_and_edit_affiliate_details.html)

### 2. Cấu hình & Tính toán Hoa hồng (Commission & Revenue Share)
Các cơ chế tính toán hoa hồng linh hoạt dựa trên doanh thu, tiền nạp, chiết khấu và cấu hình nhóm tiền tệ.
* **Cơ chế hoa hồng và chia sẻ doanh thu:**
  * [Calculate Revenue Share by Turnover](B2C/Feb2024-CalculateRevenueShareByTurnover.html) *(Tính hoa hồng dựa trên tổng doanh số giao dịch)*
  * [New Commission Table](B2C/202008-_New_Commission_Table.html) & [New Commission Setting Rule](B2C/202005-_New_Commission_Setting_Rule.html)
  * [Commission Calculation for First 3 Months](B2C/202003-_Commission_Calculation_for_First_3_months.html)
  * [Add Rebate/Bonus to Affiliate Commission](B2C/202009-_Add_RebateBonus_to_Affiliate_Commission.html)
* **Cấu hình tiền tệ & Nhóm doanh thu:**
  * [Add Base Currency in Affiliate System](B2C/202006-_Add_Base_Currency_in_Affiliate_system.html)
  * [New Setting for Revenue Share Group](B2C/202007-_New_Setting_for_Revenue_Share_Group.html)

### 3. Phân tích Thắng/Thua (Win/Loss Analysis & Reports)
Công cụ đối soát mạnh mẽ giúp đo lường hiệu năng của người chơi và lợi nhuận hệ thống theo các chiều dữ liệu khác nhau.
* **Các dạng báo cáo Win/Loss cốt lõi:**
  * [Win/Loss Analysis Report Overview](B2C/WinLoss_Analysis_Report.html)
  * [WL Report Group by Player](B2C/WL_Report_GroupbyPlayer.html) | [Group by Product](B2C/WL_Report_GroupbyProduct.html) | [Group by Currency](B2C/WL_Report_GroupbyCurrency.html)
  * [WL Report Group by Date](B2C/WL_Report_GroupbyDate.html) | [Group by Month](B2C/WL_Report_GroupbyMonth.html)
  * [WL Analysis - Support House View](B2C/022024_-_Win_Loss_Analysis_-_Support_house_view.html)
* **Cải tiến & Tối ưu hóa:**
  * [Support All Time Zones & GGR Correction for P2P](B2C/202102_Win_Loss_Analysis_Enhancement_Support_all_time_zones_and_Correct_GGR_for_P2P_product.html)
  * [Add Total Bonus, Deposit and Withdrawal info](B2C/202012_Win_Loss_Analysis_Enhancement_Add_Total_Bonus_Deposit_and_Withdrawal_info.html)
  * [Support Quick Download](B2C/202103_WL_Analysis_-_Support_quick_download_.html) | [Support Betlist](B2C/202103_-_WL_Analysis_-_Support_betlist.html)
  * [Add Closing Balance](B2C/202105_-_Win_Loss_Analysis_-_Add_Closing_Balance.html) | [Add Jackpot Information](B2C/202107_-_Win_Loss_Analysis_-_Add_Jackpot_Information.html)

### 4. Báo cáo Tiếp thị & Kênh Quảng bá (Marketing & Sales Reports)
Giúp theo dõi chiến dịch thu hút người dùng mới (NRU) và phân tích luồng tiền từ các chiến dịch tiếp thị.
* **Báo cáo Tiếp thị:**
  * [NovaCash Marketing Report](B2C/202006_-_NovaCash_Marketing_Report.html)
  * [Marketing Report - Phase 1](B2C/202007_Marketing_report_-_Phase1.html) | [Phase 2](B2C/202007_Marketing_report_-_Phase2.html) | [Phase 3](B2C/202010_Marketing_report_-_Phase3.html)
  * [Marketing Report - Net Cash Amount](B2C/202104_-_Marketing_Report_-_Net_Cash_Amount_.html)
  * [Marketing Report - Add "Active NRU"](B2C/Marketing_Report_-_Add_new__Active_NRU_.html)
* **Quản lý kênh & Số liệu đăng ký:**
  * [Manage Marketing Channel](B2C/202304_-_Manage_Marketing_Channel_\(Marketing_Management\).html)
  * [Signup URL by App & Cashback/Rebate](B2C/Marketing_Report_-_SignupURL_by_App_Include_CashBackRebate_and_Support_Brand_Filter.html)
* **Báo cáo Bán hàng:**
  * [Sales Report Phase 1 Amendment 1](B2C/Sales_Report_Phase1_Amendment_1.html)
  * [Sales Report Phase 2](B2C/Sales_Report_Phase2.html)

### 5. Tích hợp Sản phẩm Game (Product Integrations)
Quy chuẩn hóa việc tích hợp trò chơi từ các nhà cung cấp bên thứ ba vào hệ thống ví B2C.
* **Saba & Sabaclub:**
  * [Saba Product Win/Loss](B2C/Saba_Product_WIn_Loss.html)
  * [Implementing Sabaclub Free Bets](B2C/NVC-_Implementing_Sabaclub_Free_Bets.html)
* **Hợp nhất sản phẩm:**
  * [Merge VS Product](B2C/012024-MergeVSproduct.html)
  * [Apply Change from 12Bet to N8B & N8G](B2C/202003-_Apply_Change_from_12Bet_to_N8B_&_N8G.html)

### 6. Phân quyền & Quản trị Hệ thống (Permissions & Admin Operations)
Bảo vệ tính toàn vẹn dữ liệu thông qua các chính sách giới hạn phạm vi truy cập dữ liệu (Data Isolation).
* **Phân quyền dữ liệu nâng cao:**
  * [New Permission for Specific Data](B2C/202301_New_permission_for_specific_data.html)
  * [Set Data Limits Function](B2C/062023_-_Set_data_limits_function.html)
  * [Last X Days Limitation](B2C/202107_-_Last_x_days_Limitation.html)
* **Quản lý Tiền tệ Hệ thống:**
  * [Currency Permission](B2C/202106_-_Currency_Permission.html)
  * [Add New Currencies (KRQ, BRL, JPY, etc.)](B2C/052024-Add_KRQ_BRL_JPY.html)

---

## 🚀 Hướng dẫn Đọc và Sử dụng Tài liệu

1. **Xem trực tiếp trên Trình duyệt:**
   Vì toàn bộ đặc tả được viết dưới dạng HTML chuẩn, bạn chỉ cần mở tệp tin bất kỳ bằng bất kỳ trình duyệt web nào (Chrome, Edge, Firefox, Safari) để xem cấu trúc giao diện trực quan và đầy đủ css/js đi kèm.
2. **Sử dụng Index chung:**
   Mở tệp [index.html](index.html) tại thư mục gốc để có bảng mục lục phân cấp, hỗ trợ click mở nhanh tất cả tài liệu.
3. **Cập nhật Đặc tả mới:**
   Khi có tính năng B2C mới:
   - Hãy tạo file đặc tả HTML mới trong thư mục `B2C/`.
   - Sử dụng định dạng đặt tên có tiền tố năm/tháng để dễ dàng theo dõi thời gian (ví dụ: `YYYYMM-Ten_Feature.html`).
   - Cập nhật liên kết của file mới vào danh sách trong [index.html](index.html) và bổ sung vào nhóm tương ứng ở file `README.md` này để các thành viên khác dễ dàng theo dõi.
