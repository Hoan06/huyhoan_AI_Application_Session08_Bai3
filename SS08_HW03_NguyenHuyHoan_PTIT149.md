PHẦN 1: Phân tích các điểm vi phạm Clean Code của đoạn mã gốc
Qua rà soát mã nguồn do lập trình viên cũ bàn giao, đoạn code gặp phải các lỗi nghiêm trọng sau về tiêu chuẩn thiết kế:
Lỗi "Arrow Anti-pattern" (Mũi tên lồng nhau): Đoạn mã sử dụng tới 6 tầng if-else lồng nhau (if list != null => for => if a != null => if a.getBranch() => if activeOnly => if status == ACTIVE). Điều này làm tăng độ phức tạp nhận thức (Cognitive Complexity), khiến code cực kỳ khó đọc và khó bảo trì.
Đặt tên biến vô nghĩa: Tên hàm calc viết tắt, tên danh sách đầu vào list, tên biến chạy a vi phạm quy tắc đặt tên tường minh trong Clean Code.
Lặp code (Code Duplication): Khối lệnh kiểm tra và cộng dồn số dư if (a.getBalance() > 0) { total += a.getBalance(); } bị lặp lại y hệt nhau ở cả 2 nhánh của if (activeOnly).
Thiếu khả năng mở rộng & Giám sát: Không sử dụng các tính năng hiện đại như Stream API làm mã nguồn bị dài dòng (boiler-plate), thiếu tầng giao dịch dữ liệu an toàn (@Transactional) và không hề có log ghi nhận trạng thái xử lý lỗi hay thống kê dữ liệu.

PHẦN 2: Nội dung Chuỗi Prompt Cải tiến nâng cao (Refinement Chain - 3 Vòng)
Lượt Prompt 1: Robustness & Clean Code Tầng Thô
PROMPT VÒNG 1:
"Bạn là một Chuyên gia Clean Code. Hãy refactor phương thức calc trong lớp LedgerBalanceCalculator dưới đây.
Yêu cầu:
Áp dụng kỹ thuật 'Guard Clauses' (Kiểm tra điều kiện sai để thoát sớm) để làm phẳng hoàn toàn các câu lệnh if-else lồng nhau.
Đổi tên hàm, tên các biến đầu vào và biến cục bộ (ví dụ: list, a, calc) thành các tên tiếng Anh rõ ràng, có nghĩa và tuân thủ CamelCase.
Mã nguồn gốc:
[Dán đoạn code gốc của bài tập vào đây]"
Lượt Prompt 2: Tối ưu kiến trúc (Maintainability & OOP) với Java 17
PROMPT VÒNG 2:
"Dựa trên mã nguồn đã làm sạch ở Vòng 1, hãy tiếp tục tối ưu hóa bằng cách:
Sử dụng Java 17 Stream API (filter, map, sum...) để loại bỏ hoàn toàn vòng lặp for truyền thống, giúp mã nguồn ngắn gọn và mang tính khai báo (declarative style).
Đảm bảo xử lý logic linh hoạt cho flag activeOnly.
Bổ sung annotation @Transactional(readOnly = true) của Spring Framework lên cấp độ class/method để tối ưu hóa hiệu năng truy vấn database."
Lượt Prompt 3: Logging & Context Tuning (Hoàn thiện Doanh nghiệp)
PROMPT VÒNG 3:
"Đây là bước hoàn thiện cuối cùng để đưa code vào production. Hãy tích hợp thư viện Lombok bằng cách:
Sử dụng annotation @Slf4j để thay thế log thủ công.
Thêm log ở cấp độ log.info để ghi nhận: Số lượng tài khoản thực tế được duyệt qua sau khi filter theo chi nhánh, và tổng số dư tài khoản (total balance) tính toán được cuối cùng.
Xuất ra mã nguồn Java hoàn chỉnh, sẵn sàng chạy trong dự án Spring Boot thực tế."

PHẦN 3: Minh chứng chạy thực tế (Text log phản hồi ở lượt chat cuối cùng)
Dưới đây là mã nguồn Java hoàn chỉnh đạt chuẩn Production-ready sau khi đi qua toàn bộ chuỗi cải tiến Refinement Process:
Java
package com.securebank.ledger.service;

import com.securebank.ledger.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

/\*\*

- Service responsible for calculating branch ledger balances.
- Optimised using Java 17 Stream API and clean code architecture.
  \*/
  @Slf4j
  @Service
  @Transactional(readOnly = true)
  public class LedgerBalanceCalculator {

      private static final String ACTIVE_STATUS = "ACTIVE";

      /**
       * Calculates the total positive balance for a specific branch.
       *
       * @param accounts          the list of all bank accounts
       * @param targetBranch      the branch code to filter by
       * @param isAciveOnlyFilter true if only active accounts should be accumulated
       * @return total calculated balance as double
       */
      public double calculateTotalBranchBalance(List<Account> accounts, String targetBranch, boolean isAciveOnlyFilter) {
          // Guard clause: Return early if input list is null or empty
          if (accounts == null || accounts.isEmpty()) {
              log.info("Account list is empty or null. Returning 0.0 balance.");
              return 0.0;
          }

          // Functional pipeline processing via Java 17 Stream API
          double totalBalance = accounts.stream()
                  .filter(Objects::nonNull)
                  .filter(account -> targetBranch.equals(account.getBranch()))
                  .filter(account -> !isAciveOnlyFilter || ACTIVE_STATUS.equals(account.getStatus()))
                  .mapToDouble(Account::getBalance)
                  .filter(balance -> balance > 0) // Accumulate only positive balances
                  .sum();

          // Business tracking audit log
          log.info("Ledger Calculation Completed - Branch: [{}], Active Only Filter: [{}], Total Calculated Balance: [{}]",
                  targetBranch, isAciveOnlyFilter, totalBalance);

          return totalBalance;
      }

  }
