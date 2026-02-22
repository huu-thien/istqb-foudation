# TỪ VỰNG SONG NGỮ ISTQB - ENGLISH-VIETNAMESE GLOSSARY

## Hướng dẫn sử dụng

Đây là bảng thuật ngữ song ngữ Anh-Việt cho các từ khóa quan trọng trong ISTQB Foundation Level.

**Lưu ý quan trọng**:

- Trong thi ISTQB và công việc thực tế, **sử dụng thuật ngữ tiếng Anh**
- Phần tiếng Việt chỉ để **giúp bạn hiểu** nghĩa
- Một số thuật ngữ **không nên dịch** ra tiếng Việt (giữ nguyên tiếng Anh)

**Ký hiệu**:

- **(K1)**: Thuật ngữ cần nhớ (Remember level)
- **(K2)**: Thuật ngữ cần hiểu sâu (Understand level)
- **(K3)**: Thuật ngữ cần biết áp dụng (Apply level)
- **[ISTQB]**: Định nghĩa chính thức từ ISTQB Glossary

---

## A - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh                           | Cấp độ | Tiếng Việt                            | Định nghĩa                                                                                                       | Ghi chú                                                                       |
| --------------------------------------------- | ------ | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Acceptance Criteria**                       | K2     | Tiêu chí chấp nhận                    | Các điều kiện mà một sản phẩm phải đáp ứng để được chấp nhận bởi người dùng, khách hàng, hoặc bên liên quan khác | Ví dụ: "User có thể login bằng email và password trong vòng 2 giây"           |
| **Acceptance Testing**                        | K2     | Kiểm thử chấp nhận                    | Loại testing kiểm tra xem hệ thống có đáp ứng yêu cầu và sẵn sàng để deploy không                                | Các loại: User Acceptance Testing (UAT), Operational Acceptance Testing (OAT) |
| **Accuracy**                                  | K1     | Độ chính xác                          | Mức độ mà kết quả thực tế gần với kết quả mong đợi                                                               |                                                                               |
| **Actual Result**                             | K2     | Kết quả thực tế                       | Kết quả quan sát được khi thực hiện test case                                                                    | So sánh với: Expected Result (Kết quả mong đợi)                               |
| **Ad Hoc Testing**                            | K1     | Kiểm thử tùy ý                        | Testing không có thiết kế test case chính thức, thường dựa vào kinh nghiệm                                       |                                                                               |
| **Agile Software Development**                | K2     | Phát triển phần mềm Agile             | Phương pháp phát triển lặp và gia tăng, tập trung vào collaboration và feedback nhanh                            |                                                                               |
| **Alpha Testing**                             | K1     | Kiểm thử Alpha                        | Testing do internal users thực hiện tại văn phòng nhà phát triển                                                 |                                                                               |
| **Anomaly**                                   | K1     | Bất thường, lỗi                       | Bất kỳ điều gì lệch khỏi kỳ vọng. Đồng nghĩa với defect, fault, problem                                          |                                                                               |
| **API Testing**                               | K1     | Kiểm thử API                          | Testing các Application Programming Interfaces trực tiếp, độc lập với UI                                         |                                                                               |
| **ATDD (Acceptance Test-Driven Development)** | K2     | Phát triển dẫn dắt bởi test chấp nhận | Cách tiếp cận viết acceptance tests TRƯỚC khi viết code                                                          | Format: Given-When-Then                                                       |

## B - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh                   | Cấp độ | Tiếng Việt                     | Định nghĩa                                                                      | Ghi chú                                                |
| ------------------------------------- | ------ | ------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **Basis Test Set**                    | K1     | Tập test cơ sở                 | Tập hợp test cases đạt được 100% coverage theo một tiêu chí nhất định           |                                                        |
| **BDD (Behavior-Driven Development)** | K2     | Phát triển dẫn dắt bởi hành vi | Cách tiếp cận phát triển dựa trên behavior mong muốn, sử dụng ngôn ngữ tự nhiên |                                                        |
| **Beta Testing**                      | K1     | Kiểm thử Beta                  | Testing do external users thực hiện trong môi trường thực tế của họ             |                                                        |
| **Black-Box Testing**                 | K2     | Kiểm thử hộp đen               | Testing technique dựa trên specification mà không cần biết cấu trúc bên trong   | Ví dụ: EP, BVA, Decision Table, State Transition       |
| **Boundary Value**                    | K3     | Giá trị biên                   | Giá trị ở ranh giới của một partition (min, max value)                          |                                                        |
| **Boundary Value Analysis (BVA)**     | K3     | Phân tích giá trị biên         | Test technique tập trung vào testing các giá trị tại biên của partitions        | Types: 2-value BVA, 3-value BVA                        |
| **Branch**                            | K2     | Nhánh                          | Một đường đi có thể từ một decision point trong code                            |                                                        |
| **Branch Coverage**                   | K3     | Độ bao phủ nhánh               | Phần trăm branches được execute bởi test cases                                  | Công thức: (Branches executed / Total branches) × 100% |
| **Bug**                               | K1     | Lỗi                            | Thuật ngữ thông dụng cho defect/fault. Đồng nghĩa với error, fault, defect      |                                                        |

## C - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh               | Cấp độ | Tiếng Việt                      | Định nghĩa                                                                           | Ghi chú                                                       |
| --------------------------------- | ------ | ------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| **Change-Related Testing**        | K2     | Kiểm thử liên quan đến thay đổi | Testing sau khi có thay đổi code, bao gồm confirmation testing và regression testing |                                                               |
| **Checklist-Based Testing**       | K2     | Kiểm thử dựa trên checklist     | Experience-based technique sử dụng checklist về những gì cần test                    |                                                               |
| **Code Coverage**                 | K2     | Độ bao phủ code                 | Đo lường mức độ code được execute bởi tests                                          | Types: Statement coverage, Branch coverage, Path coverage     |
| **Component**                     | K1     | Thành phần                      | Phần nhỏ nhất có thể test được của hệ thống                                          | function, class, module                                       |
| **Component Integration Testing** | K2     | Kiểm thử tích hợp thành phần    | Testing các interface và interaction giữa các components                             |                                                               |
| **Component Testing**             | K2     | Kiểm thử thành phần             | Testing các components riêng lẻ                                                      | Còn gọi là unit testing, module testing                       |
| **Concurrency**                   | K1     | Đồng thời                       | Khả năng nhiều users hoặc processes hoạt động cùng lúc                               |                                                               |
| **Confirmation Testing**          | K2     | Kiểm thử xác nhận               | Testing để xác nhận một defect đã được fix                                           | Còn gọi là re-testing                                         |
| **Configuration Management**      | K2     | Quản lý cấu hình                | Quản lý tất cả testware và work products, đảm bảo version control                    |                                                               |
| **Coverage**                      | K2     | Độ bao phủ                      | Phần trăm test basis được cover bởi test cases                                       | Ví dụ: Requirement coverage, code coverage, decision coverage |
| **Coverage Item**                 | K2     | Mục bao phủ                     | Một item cần được test                                                               | requirement, branch, statement, etc                           |

## D - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh           | Cấp độ | Tiếng Việt            | Định nghĩa                                                                               | Ghi chú                                                                                                     |
| ----------------------------- | ------ | --------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Debugging**                 | K2     | Gỡ lỗi                | Quá trình tìm, phân tích và remove defects trong code                                    | Testing tìm defects, Debugging fix defects                                                                  |
| **Decision**                  | K2     | Quyết định            | Điểm trong code có thể đi theo nhiều đường                                               | if, switch, loop                                                                                            |
| **Decision Coverage**         | K3     | Độ bao phủ quyết định | Phần trăm decision outcomes được test                                                    | Tương đương với branch coverage                                                                             |
| **Decision Table**            | K3     | Bảng quyết định       | Kỹ thuật test technique dùng bảng để thể hiện các combinations của conditions và actions | Types: Full decision table, Minimized decision table                                                        |
| **Defect**                    | K2     | Khuyết tật, lỗi       | [ISTQB] Imperfection trong work product mà nó không đáp ứng requirements                 | Đồng nghĩa: Bug, fault, error, problem                                                                      |
| **Defect Density**            | K1     | Mật độ lỗi            | Số defects trên một đơn vị                                                               | per line of code, per function point                                                                        |
| **Defect Management**         | K3     | Quản lý lỗi           | Quy trình nhận biết, ghi nhận, phân loại, và theo dõi defects                            |                                                                                                             |
| **Defect Report**             | K3     | Báo cáo lỗi           | Document chi tiết một defect                                                             | Bao gồm: ID, title, description, steps to reproduce, expected vs actual results, severity, priority, status |
| **Definition of Done (DoD)**  | K2     | Định nghĩa hoàn thành | Tập các tiêu chí một user story phải đáp ứng để được coi là Done                         | Ví dụ: "Code written, reviewed, tested, and deployed"                                                       |
| **Definition of Ready (DoR)** | K2     | Định nghĩa sẵn sàng   | Tập các tiêu chí một user story phải đáp ứng trước khi vào sprint                        |                                                                                                             |
| **DevOps**                    | K2     | DevOps                | Phương pháp kết hợp Development và Operations để tăng tốc delivery                       | CI/CD, automation, continuous testing                                                                       |
| **Dynamic Testing**           | K2     | Kiểm thử động         | Testing bằng cách EXECUTE code                                                           | Khác với: Static testing (không execute code)                                                               |

## E - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh               | Cấp độ | Tiếng Việt            | Định nghĩa                                                                              | Ghi chú                                          |
| --------------------------------- | ------ | --------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------ |
| **Endurance Testing**             | K1     | Kiểm thử độ bền       | Performance testing để kiểm tra stability của hệ thống trong thời gian dài              |                                                  |
| **Entry Criteria**                | K2     | Tiêu chí vào          | Các điều kiện cần đáp ứng TRƯỚC KHI bắt đầu một test activity                           | Ví dụ: "All test cases reviewed and approved"    |
| **Equivalence Partition**         | K3     | Phân vùng tương đương | Một tập hợp các giá trị được xử lý giống nhau bởi test object                           |                                                  |
| **Equivalence Partitioning (EP)** | K3     | Phân vùng tương đương | Test technique chia input/output thành các partitions có thể được test với một đại diện | Types: Valid partition, Invalid partition        |
| **Error**                         | K2     | Sai sót               | [ISTQB] Hành động của con người tạo ra kết quả sai                                      | Error → Defect → Failure                         |
| **Error Guessing**                | K2     | Đoán lỗi              | Experience-based technique dựa vào kinh nghiệm tester để dự đoán nơi có thể có defects  |                                                  |
| **Exhaustive Testing**            | K2     | Kiểm thử toàn diện    | Testing tất cả combinations của inputs và preconditions                                 | KHÔNG THỂ thực hiện (Testing Principle #2)       |
| **Exit Criteria**                 | K2     | Tiêu chí ra           | Các điều kiện cần đáp ứng để HOÀN THÀNH một test activity                               | Ví dụ: "All critical defects fixed and verified" |
| **Expected Result**               | K2     | Kết quả mong đợi      | Kết quả dự kiến từ test basis khi execute một test case                                 | So sánh với: Actual Result                       |
| **Exploratory Testing**           | K2     | Kiểm thử khám phá     | Testing không có test cases chi tiết trước, tester vừa design vừa execute vừa learn     | Format: Session-based testing                    |

## F - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh    | Cấp độ | Tiếng Việt              | Định nghĩa                                                            | Ghi chú                                                 |
| ---------------------- | ------ | ----------------------- | --------------------------------------------------------------------- | ------------------------------------------------------- |
| **Fail**               | K1     | Thất bại, fail          | Test case cho kết quả khác với expected result                        |                                                         |
| **Failure**            | K2     | Hỏng hóc, lỗi phát sinh | [ISTQB] Sự kiện test object không thực hiện đúng function như yêu cầu | Error → Defect → Failure                                |
| **Failure Rate**       | K1     | Tỷ lệ hỏng hóc          | Tỷ lệ failures xảy ra trong một khoảng thời gian                      |                                                         |
| **False Negative**     | K1     | Âm tính giả             | Test PASS nhưng thực tế có defect                                     | nguy hiểm nhất!                                         |
| **False Positive**     | K1     | Dương tính giả          | Test FAIL nhưng thực tế không có defect                               | do test case sai hoặc môi trường                        |
| **Fault**              | K1     | Lỗi                     | Đồng nghĩa với defect, bug. Imperfection có thể gây ra failure        |                                                         |
| **Functional Testing** | K2     | Kiểm thử chức năng      | Testing tập trung vào "what" the system does (CHỨC NĂNG)              | Khác với: Non-functional testing (HOW the system works) |

## G - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh | Cấp độ | Tiếng Việt  | Định nghĩa                                     | Ghi chú                                                               |
| ------------------- | ------ | ----------- | ---------------------------------------------- | --------------------------------------------------------------------- |
| **Given-When-Then** | K2     | Cho-Khi-Thì | Format viết acceptance criteria trong BDD/ATDD | **Given**: Preconditions, **When**: Action, **Then**: Expected result |

## H - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh | Cấp độ | Tiếng Việt      | Định nghĩa                                         | Ghi chú |
| ------------------- | ------ | --------------- | -------------------------------------------------- | ------- |
| **Happy Path**      | K1     | Đường đi vui vẻ | Scenario mà không có errors hoặc exceptions xảy ra |         |

## I - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh               | Cấp độ | Tiếng Việt                  | Định nghĩa                                                                 | Ghi chú                                                                                                                       |
| --------------------------------- | ------ | --------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Impact Analysis**               | K2     | Phân tích tác động          | Đánh giá change ảnh hưởng đến những phần nào của hệ thống                  |                                                                                                                               |
| **Incident**                      | K1     | Sự cố                       | Bất kỳ sự kiện nào cần điều tra. Có thể là defect hoặc không               |                                                                                                                               |
| **Incremental Development Model** | K2     | Mô hình phát triển gia tăng | Phát triển hệ thống qua nhiều increments, mỗi increment thêm functionality |                                                                                                                               |
| **Independence of Testing**       | K2     | Tính độc lập của kiểm thử   | Mức độ separation giữa testers và developers                               | Levels: Self-testing → Team testing → Independent test team → Third-party testing                                             |
| **Inspection**                    | K2     | Thanh tra                   | Loại formal review có process nghiêm ngặt, tìm defects trong work products | Roles: Author, Moderator, Scribe, Reviewers, Manager                                                                          |
| **Integration**                   | K2     | Tích hợp                    | Quá trình kết hợp các components hoặc systems lại với nhau                 |                                                                                                                               |
| **Integration Testing**           | K2     | Kiểm thử tích hợp           | Testing các interfaces giữa components hoặc systems                        | Types: Component integration testing, System integration testing                                                              |
| **INVEST Criteria**               | K2     | Tiêu chí INVEST             | Tiêu chí cho user story tốt                                                | **I**ndependent, **N**egotiable, **V**aluable, **E**stimable, **S**mall, **T**estable                                         |
| **ISO 25010**                     | K2     | ISO 25010                   | Standard định nghĩa 8 quality characteristics                              | Functional Suitability, Performance Efficiency, Compatibility, Usability, Reliability, Security, Maintainability, Portability |
| **Iterative Development Model**   | K2     | Mô hình phát triển lặp      | Phát triển qua nhiều iterations, mỗi iteration refine sản phẩm             |                                                                                                                               |

## L - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh | Cấp độ | Tiếng Việt    | Định nghĩa                                                               | Ghi chú                   |
| ------------------- | ------ | ------------- | ------------------------------------------------------------------------ | ------------------------- |
| **Load Generator**  | K1     | Trình tạo tải | Tool tạo ra load cho performance testing                                 | simulate concurrent users |
| **Load Testing**    | K1     | Kiểm thử tải  | Performance testing để xem hệ thống hoạt động thế nào dưới expected load |                           |

## M - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh     | Cấp độ | Tiếng Việt        | Định nghĩa                                                           | Ghi chú                                                  |
| ----------------------- | ------ | ----------------- | -------------------------------------------------------------------- | -------------------------------------------------------- |
| **Maintenance Testing** | K2     | Kiểm thử bảo trì  | Testing sau khi hệ thống đã được deploy và có modifications/upgrades | Triggers: Modifications, Migrations/Upgrades, Retirement |
| **Manual Testing**      | K1     | Kiểm thử thủ công | Testing được thực hiện bởi con người                                 | không dùng automation tools                              |
| **Metrics**             | K2     | Chỉ số đo lường   | Các measurement để track quality, progress, hoặc effectiveness       | Ví dụ: Defect density, test coverage, pass rate          |
| **Moderator**           | K2     | Người điều phối   | Role chủ trì review meeting, đảm bảo quy trình được tuân thủ         |                                                          |

## N - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh        | Cấp độ | Tiếng Việt             | Định nghĩa                                                                 | Ghi chú                                                                |
| -------------------------- | ------ | ---------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Negative Testing**       | K1     | Kiểm thử âm tính       | Testing với invalid/unexpected inputs để xem hệ thống xử lý errors thế nào |                                                                        |
| **Non-Functional Testing** | K2     | Kiểm thử phi chức năng | Testing tập trung vào "HOW WELL" the system works                          | Examples: Performance, security, usability, reliability, compatibility |

## O - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh | Cấp độ | Tiếng Việt       | Định nghĩa                     | Ghi chú                            |
| ------------------- | ------ | ---------------- | ------------------------------ | ---------------------------------- |
| **Oracle**          | K1     | Nguồn tham chiếu | Nguồn xác định expected result | spec, existing system, user expert |

## P - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh        | Cấp độ | Tiếng Việt              | Định nghĩa                                                                                      | Ghi chú                                                               |
| -------------------------- | ------ | ----------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **Pass**                   | K1     | Đạt, pass               | Test case cho kết quả giống với expected result                                                 |                                                                       |
| **Path**                   | K2     | Đường đi                | Một chuỗi các events từ entry đến exit point trong component/system                             |                                                                       |
| **Performance Efficiency** | K2     | Hiệu năng               | Mức độ hệ thống sử dụng tài nguyên hiệu quả                                                     | Includes: Time behavior, Resource utilization, Capacity               |
| **Performance Testing**    | K2     | Kiểm thử hiệu năng      | Testing đo lường performance characteristics                                                    | Types: Load testing, Stress testing, Spike testing, Endurance testing |
| **Pesticide Paradox**      | K2     | Nghịch lý thuốc trừ sâu | Testing Principle #5 - Nếu chạy đi chạy lại cùng tests, chúng sẽ không còn tìm được defects mới |                                                                       |
| **Portability**            | K1     | Tính di động            | Mức độ dễ dàng transfer hệ thống sang môi trường khác                                           |                                                                       |
| **Positive Testing**       | K1     | Kiểm thử dương tính     | Testing với valid/expected inputs                                                               |                                                                       |
| **Postcondition**          | K2     | Điều kiện sau           | Trạng thái của hệ thống SAU KHI execute test case                                               |                                                                       |
| **Precondition**           | K2     | Điều kiện trước         | Trạng thái của hệ thống cần có TRƯỚC KHI execute test case                                      |                                                                       |
| **Priority**               | K3     | Độ ưu tiên              | Mức độ quan trọng để fix defect TỪ BUSINESS PERSPECTIVE                                         | Levels: High, Medium, Low. Khác với: Severity                         |
| **Product Risk**           | K3     | Rủi ro sản phẩm         | Risk liên quan đến product quality                                                              | defects, failures. Khác với: Project risk                             |
| **Project Risk**           | K2     | Rủi ro dự án            | Risk ảnh hưởng đến ability to achieve project objectives                                        | late delivery, budget overrun                                         |

## Q - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh        | Cấp độ | Tiếng Việt           | Định nghĩa                                                                | Ghi chú                              |
| -------------------------- | ------ | -------------------- | ------------------------------------------------------------------------- | ------------------------------------ |
| **Quality**                | K2     | Chất lượng           | [ISTQB] Mức độ một sản phẩm đáp ứng stated/implied needs của stakeholders |                                      |
| **Quality Assurance (QA)** | K2     | Đảm bảo chất lượng   | Process-oriented activities để ensure processes được follow đúng          | Khác với: Testing (product-oriented) |
| **Quality Control (QC)**   | K1     | Kiểm soát chất lượng | Product-oriented activities để kiểm tra product quality                   | Testing là một phần của QC           |

## R - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh            | Cấp độ | Tiếng Việt                | Định nghĩa                                                                       | Ghi chú                                                              |
| ------------------------------ | ------ | ------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Ramp Down**                  | K1     | Giảm tải                  | Giảm load dần trong performance testing                                          |                                                                      |
| **Ramp Up**                    | K1     | Tăng tải                  | Tăng load dần trong performance testing                                          |                                                                      |
| **Regression Testing**         | K2     | Kiểm thử hồi quy          | Testing để xác nhận changes không gây ra unintended side effects                 | Khi nào: After bug fix, new feature, refactoring, environment change |
| **Reliability**                | K2     | Độ tin cậy                | Mức độ hệ thống perform đúng functions trong specified conditions và time period |                                                                      |
| **Requirement**                | K1     | Yêu cầu                   | Điều mà stakeholder cần từ hệ thống                                              | Types: Functional requirements, Non-functional requirements          |
| **Requirements-Based Testing** | K2     | Kiểm thử dựa trên yêu cầu | Black-box technique design test cases từ requirements                            |                                                                      |
| **Retrospective**              | K2     | Họp hồi tưởng             | Meeting sau sprint/iteration để review what went well/wrong và improve           |                                                                      |
| **Review**                     | K2     | Xem xét, đánh giá         | Type of static testing trong đó work product được examined bởi stakeholders      | Types: Informal review, Walkthrough, Technical review, Inspection    |
| **Reviewer**                   | K2     | Người đánh giá            | Role tham gia review và provide feedback                                         |                                                                      |
| **Risk**                       | K2     | Rủi ro                    | Factor có thể gây ra negative consequences trong tương lai                       | Components: Likelihood × Impact                                      |
| **Risk Analysis**              | K3     | Phân tích rủi ro          | Quá trình identify và assess risks                                               | Steps: Risk identification → Risk assessment                         |
| **Risk-Based Testing**         | K3     | Kiểm thử dựa trên rủi ro  | Approach ưu tiên testing dựa trên risk levels                                    |                                                                      |
| **Risk Control**               | K2     | Kiểm soát rủi ro          | Quá trình implement actions để giảm risk                                         | Actions: Mitigation, Monitoring                                      |
| **Risk Level**                 | K3     | Mức độ rủi ro             | Qualitative/quantitative measure của risk                                        | Formula: Risk Level = Likelihood × Impact                            |
| **Root Cause**                 | K2     | Nguyên nhân gốc rễ        | Nguyên nhân cơ bản gây ra defects                                                | Fix root cause sẽ prevent similar defects                            |

## S - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh                       | Cấp độ | Tiếng Việt                   | Định nghĩa                                                                     | Ghi chú                                                      |
| ----------------------------------------- | ------ | ---------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Sanity Testing**                        | K1     | Kiểm thử lý trí              | Quick testing để xác định có nên proceed với testing chi tiết không            |                                                              |
| **SDLC (Software Development Lifecycle)** | K2     | Vòng đời phát triển phần mềm | Các phases từ conception đến retirement của software                           | Models: Waterfall, V-model, Agile, Iterative, Incremental    |
| **Security Testing**                      | K1     | Kiểm thử bảo mật             | Testing để đánh giá khả năng bảo vệ data và maintain security                  |                                                              |
| **Sequential Development Model**          | K2     | Mô hình phát triển tuần tự   | SDLC model mà mỗi phase phải hoàn thành trước khi sang phase tiếp theo         | Examples: Waterfall, V-model                                 |
| **Service Virtualization**                | K1     | Ảo hóa dịch vụ               | Method emulate behavior của components/services không available                |                                                              |
| **Severity**                              | K3     | Mức độ nghiêm trọng          | Mức độ impact của defect LÊN HỆ THỐNG                                          | Levels: Critical, Major, Minor, Trivial. Khác với: Priority  |
| **Shift Left**                            | K2     | Dịch trái                    | Approach làm testing sớm hơn trong SDLC để tìm defects sớm                     |                                                              |
| **Smoke Testing**                         | K1     | Kiểm thử khói                | Subset của tests chạy để verify basic functionality trước khi testing chi tiết |                                                              |
| **Spike Testing**                         | K1     | Kiểm thử đột biến            | Performance testing với sudden bursts của peak loads                           |                                                              |
| **Stakeholder**                           | K2     | Bên liên quan                | Người/nhóm có interest trong activities/outcomes của project/system            |                                                              |
| **State Diagram**                         | K3     | Biểu đồ trạng thái           | Diagram thể hiện states của system và transitions giữa chúng                   |                                                              |
| **State Transition Testing**              | K3     | Kiểm thử chuyển trạng thái   | Black-box technique design tests từ state diagrams/state tables                | Coverage: All states, Valid transitions, All transitions     |
| **Statement**                             | K2     | Câu lệnh                     | Một entity in code có thể execute                                              | một dòng code thực thi                                       |
| **Statement Coverage**                    | K3     | Độ bao phủ câu lệnh          | Phần trăm statements được execute bởi test cases                               | Công thức: (Statements executed / Total statements) × 100%   |
| **Static Analysis**                       | K1     | Phân tích tĩnh               | Analysis của code structure mà không execute                                   | dùng tools                                                   |
| **Static Testing**                        | K2     | Kiểm thử tĩnh                | Testing work products mà KHÔNG EXECUTE code                                    | Methods: Reviews, Static analysis. Khác với: Dynamic testing |
| **Stress Testing**                        | K1     | Kiểm thử căng thẳng          | Performance testing dưới load vượt quá limits bình thường                      |                                                              |
| **Stub**                                  | K1     | Stub                         | Skeletal/temporary implementation của component                                | thay cho actual component                                    |
| **System Integration Testing**            | K2     | Kiểm thử tích hợp hệ thống   | Testing interfaces giữa systems, packages, microservices                       |                                                              |
| **System Testing**                        | K2     | Kiểm thử hệ thống            | Testing toàn bộ system như một integrated whole                                |                                                              |

**Định nghĩa**: Testing toàn bộ system như một integrated whole.

## T - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh               | Cấp độ | Tiếng Việt                  | Định nghĩa                                                                                                   | Ghi chú                                                                                                                                          |
| --------------------------------- | ------ | --------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **TDD (Test-Driven Development)** | K2     | Phát triển dẫn dắt bởi test | Approach viết tests TRƯỚC khi viết code                                                                      | Cycle: Red → Green → Refactor                                                                                                                    |
| **Technical Review**              | K2     | Đánh giá kỹ thuật           | Formal review bởi technical experts để đánh giá technical quality                                            |                                                                                                                                                  |
| **Test**                          | K1     | Bài kiểm thử                | Set of activities để identify differences giữa actual và expected results                                    |                                                                                                                                                  |
| **Test Analysis**                 | K2     | Phân tích kiểm thử          | Activity analyze test basis để identify testable features và define test conditions                          |                                                                                                                                                  |
| **Test Approach**                 | K2     | Cách tiếp cận kiểm thử      | Implementation của test strategy cho một project                                                             |                                                                                                                                                  |
| **Test Automation**               | K1     | Tự động hóa kiểm thử        | Sử dụng software tools để execute tests và compare results                                                   |                                                                                                                                                  |
| **Test Basis**                    | K2     | Cơ sở kiểm thử              | Work products dùng để derive test cases                                                                      | requirements, design, code, risk analysis                                                                                                        |
| **Test Case**                     | K2     | Ca kiểm thử                 | Set of preconditions, inputs, actions, expected results và postconditions                                    | Components: ID, Title, Preconditions, Steps, Test data, Expected results, Priority                                                               |
| **Test Closure**                  | K2     | Kết thúc kiểm thử           | Activity tổng kết testing sau khi đã đạt exit criteria                                                       |                                                                                                                                                  |
| **Test Completion Report**        | K2     | Báo cáo hoàn thành kiểm thử | Report tổng kết testing activities và results                                                                | Includes: Summary, Metrics, Outstanding defects, Lessons learned                                                                                 |
| **Test Condition**                | K2     | Điều kiện kiểm thử          | Testable aspect của component/system                                                                         | feature, function, quality attribute                                                                                                             |
| **Test Control**                  | K2     | Kiểm soát kiểm thử          | Activity take actions để meet test plan objectives dựa trên test monitoring                                  |                                                                                                                                                  |
| **Test Coverage**                 | K2     | Độ bao phủ kiểm thử         | Extent mà test cases cover test basis/code                                                                   |                                                                                                                                                  |
| **Test Data**                     | K1     | Dữ liệu kiểm thử            | Data created/selected để thỏa preconditions và inputs của test cases                                         |                                                                                                                                                  |
| **Test Design**                   | K2     | Thiết kế kiểm thử           | Activity derive và specify test cases từ test conditions                                                     |                                                                                                                                                  |
| **Test Design Technique**         | K2     | Kỹ thuật thiết kế kiểm thử  | Defined way để derive test cases                                                                             | Categories: Black-box, White-box, Experience-based                                                                                               |
| **Test Environment**              | K2     | Môi trường kiểm thử         | Hardware, software, data, và infrastructure cần để execute tests                                             |                                                                                                                                                  |
| **Test Execution**                | K2     | Thực thi kiểm thử           | Activity run tests và compare actual results với expected results                                            |                                                                                                                                                  |
| **Test Implementation**           | K2     | Triển khai kiểm thử         | Activity prepare testware needed để execute tests                                                            | scripts, data, environment                                                                                                                       |
| **Test Level**                    | K2     | Cấp độ kiểm thử             | Specific instantiation of test process                                                                       | 5 Levels: Component, Component integration, System, System integration, Acceptance testing                                                       |
| **Test Management**               | K2     | Quản lý kiểm thử            | Planning, estimating, monitoring, controlling test activities                                                |                                                                                                                                                  |
| **Test Manager**                  | K1     | Quản lý kiểm thử            | Role chịu trách nhiệm test management và test leadership                                                     |                                                                                                                                                  |
| **Test Monitoring**               | K2     | Giám sát kiểm thử           | Activity gather metrics và thông tin về test progress                                                        |                                                                                                                                                  |
| **Test Object**                   | K2     | Đối tượng kiểm thử          | Component/system được test                                                                                   |                                                                                                                                                  |
| **Test Objective**                | K2     | Mục tiêu kiểm thử           | Reason/purpose của testing                                                                                   | Examples: Find defects, Verify requirements, Gain confidence, Provide information                                                                |
| **Test Oracle**                   | K1     | Nguồn tham chiếu kiểm thử   | Xem "Oracle"                                                                                                 |                                                                                                                                                  |
| **Test Plan**                     | K3     | Kế hoạch kiểm thử           | Document mô tả test objectives, resources, approach, schedule, và activities                                 | Includes: Scope, Approach, Resources, Schedule, Entry/exit criteria, Risks                                                                       |
| **Test Planning**                 | K3     | Lập kế hoạch kiểm thử       | Activity define test objectives và approach để meet objectives trong constraints                             |                                                                                                                                                  |
| **Test Policy**                   | K1     | Chính sách kiểm thử         | High-level document mô tả testing principles và objectives của organization                                  |                                                                                                                                                  |
| **Test Procedure**                | K2     | Thủ tục kiểm thử            | Sequence of test cases in execution order                                                                    | còn gọi là test script                                                                                                                           |
| **Test Progress Report**          | K2     | Báo cáo tiến độ kiểm thử    | Report định kỳ về test progress so với test plan                                                             | Includes: Status of tests, Defects found, Risks, Issues                                                                                          |
| **Test Report**                   | K2     | Báo cáo kiểm thử            | Report về testing activities và results                                                                      | Types: Test progress report, Test completion report                                                                                              |
| **Test Script**                   | K1     | Kịch bản kiểm thử           | Xem "Test Procedure" hoặc automation script                                                                  |                                                                                                                                                  |
| **Test Session**                  | K2     | Phiên kiểm thử              | Uninterrupted period of testing                                                                              | thường dùng trong exploratory testing (time-boxed)                                                                                               |
| **Test Strategy**                 | K2     | Chiến lược kiểm thử         | High-level description của test levels, test approach, và resources cho organization/program                 |                                                                                                                                                  |
| **Test Suite**                    | K2     | Bộ kiểm thử                 | Set of test cases hoặc test procedures để execute cho specific objective                                     |                                                                                                                                                  |
| **Test Technique**                | K2     | Kỹ thuật kiểm thử           | Xem "Test Design Technique"                                                                                  |                                                                                                                                                  |
| **Test Type**                     | K2     | Loại kiểm thử               | Group of test activities để test specific characteristics                                                    | 4 Types: Functional, Non-functional, Black-box, White-box                                                                                        |
| **Testability**                   | K2     | Khả năng kiểm thử           | Degree mà test conditions có thể được established cho test object                                            |                                                                                                                                                  |
| **Tester**                        | K1     | Người kiểm thử              | Role skilled trong testing activities                                                                        |                                                                                                                                                  |
| **Testing**                       | K2     | Kiểm thử                    | [ISTQB] Process gồm planning, preparation, và evaluation để determine một test object satisfies requirements | Khác với: Debugging                                                                                                                              |
| **Testing Quadrants**             | K2     | Các góc phần tư kiểm thử    | Model với 4 quadrants support team understand test types và levels                                           | Q1: Technology-facing/Support dev, Q2: Business-facing/Support dev, Q3: Business-facing/Critique product, Q4: Technology-facing/Critique product |
| **Testware**                      | K2     | Sản phẩm kiểm thử           | Work products produced trong test process                                                                    | Examples: Test plans, test cases, test scripts, test data, test reports                                                                          |
| **Think Time**                    | K1     | Thời gian suy nghĩ          | Thời gian user nghĩ trước khi thực hiện action tiếp theo                                                     |                                                                                                                                                  |
| **Three-Point Estimation**        | K3     | Ước lượng ba điểm           | Estimation technique dùng 3 estimates                                                                        | Optimistic (a), Most likely (m), Pessimistic (b). Formula: E = (a + 4m + b) / 6                                                                  |
| **Traceability**                  | K2     | Khả năng truy vết           | Ability trace requirements → test cases → test results → defects                                             |                                                                                                                                                  |
| **Transaction**                   | K1     | Giao dịch                   | Set of activities từ initiation đến completion của one or more processes                                     |                                                                                                                                                  |

## U - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh               | Cấp độ | Tiếng Việt                    | Định nghĩa                                                                                        | Ghi chú                                 |
| --------------------------------- | ------ | ----------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **Unit Testing**                  | K2     | Kiểm thử đơn vị               | Xem "Component Testing"                                                                           |                                         |
| **Usability**                     | K2     | Khả năng sử dụng              | Mức độ user có thể sử dụng product một cách effective, efficient, và satisfying                   |                                         |
| **Usability Testing**             | K1     | Kiểm thử khả năng sử dụng     | Testing để đánh giá usability của product                                                         |                                         |
| **Use Case**                      | K1     | Ca sử dụng                    | Sequence of transactions giữa external actor và system để achieve goal                            |                                         |
| **User Acceptance Testing (UAT)** | K2     | Kiểm thử chấp nhận người dùng | Acceptance testing do intended users thực hiện                                                    |                                         |
| **User Story**                    | K2     | Câu chuyện người dùng         | High-level user/business requirement ở format: "As a [role], I want [feature], so that [benefit]" | 3 C's: Card, Conversation, Confirmation |

## V - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh | Cấp độ | Tiếng Việt       | Định nghĩa                                                           | Ghi chú                                                                                                                     |
| ------------------- | ------ | ---------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Validation**      | K2     | Xác nhận         | [ISTQB] Confirmation product meets stakeholders' actual needs        | building the RIGHT product. Khác với: Verification                                                                          |
| **Valid Partition** | K3     | Phân vùng hợp lệ | Equivalence partition chứa valid values                              | hệ thống accept                                                                                                             |
| **Verification**    | K2     | Kiểm chứng       | [ISTQB] Confirmation work product meets specified requirements       | building the product RIGHT. Khác với: Validation                                                                            |
| **Virtual User**    | K1     | Người dùng ảo    | Simulation của user activities trong performance testing             |                                                                                                                             |
| **V-Model**         | K2     | Mô hình chữ V    | Sequential SDLC model mỗi development phase tương ứng với test level | Requirements ↔ Acceptance Testing, Design ↔ System Testing, Detailed Design ↔ Integration Testing, Code ↔ Component Testing |

## W - BẢNG TỪ VỰNG

| Thuật ngữ tiếng Anh     | Cấp độ | Tiếng Việt             | Định nghĩa                                                               | Ghi chú                                                                |
| ----------------------- | ------ | ---------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| **Walkthrough**         | K2     | Duyệt bước             | Type of review mà author leads participants qua work product             |                                                                        |
| **Waterfall Model**     | K2     | Mô hình thác nước      | Sequential SDLC model mỗi phase chảy xuống phase tiếp theo như thác nước | Phases: Requirements → Design → Implementation → Testing → Maintenance |
| **White-Box Testing**   | K2     | Kiểm thử hộp trắng     | Testing technique dựa trên internal structure của test object            | Examples: Statement testing, Branch testing, Path testing              |
| **Whole Team Approach** | K2     | Cách tiếp cận toàn đội | Practice mà mọi team member chịu trách nhiệm product quality             | không chỉ testers                                                      |
| **Wideband Delphi**     | K3     | Delphi băng thông rộng | Estimation technique sử dụng expert consensus                            | Also known as: Planning Poker                                          |

---

## Các thuật ngữ KHÔNG NÊN dịch sang tiếng Việt

Những thuật ngữ sau **luôn sử dụng tiếng Anh** trong công việc:

- **Agile, Scrum, Sprint, Backlog**
- **DevOps, CI/CD, Pipeline**
- **API, REST, SOAP**
- **Bug, Defect, Issue**
- **Commit, Push, Pull Request, Merge**
- **Framework, Library, Plugin**
- **Git, GitHub, GitLab**
- **Mock, Stub, Spy**
- **Refactoring**
- **Repository, Branch**
- **Selenium, Cypress, JMeter** (tên tools)
- **UI, UX, GUI**

---

## Các thuật ngữ dễ nhầm lẫn

### 1. Error vs Defect vs Failure

- **Error (Sai sót)**: Human action → produce wrong result
- **Defect (Khuyết tật)**: Flaw in code/document (result of error)
- **Failure (Hỏng hóc)**: System deviation from expected (result of defect)
  **Flow**: Error → Defect → Failure

### 2. Verification vs Validation

- **Verification**: Are we building the product RIGHT? (theo spec)
- **Validation**: Are we building the RIGHT product? (theo user needs)

### 3. Severity vs Priority

- **Severity**: Technical impact (얼마나 nghiêm trọng?)
- **Priority**: Business urgency (cần fix sớm thế nào?)
  **Example**: Typo on homepage = Low severity, High priority

### 4. Confirmation Testing vs Regression Testing

- **Confirmation Testing**: Verify defect ĐÃ FIX
- **Regression Testing**: Verify fix không GÂY LỖI MỚI

### 5. Black-box vs White-box

- **Black-box**: Test WHAT (functionality) - không cần biết code
- **White-box**: Test HOW (structure) - cần biết code

### 6. Functional vs Non-functional

- **Functional**: WHAT system does (features)
- **Non-functional**: HOW WELL system works (performance, security)

### 7. Static vs Dynamic Testing

- **Static**: Không execute code (reviews, analysis)
- **Dynamic**: Execute code (run tests)

### 8. Test Level vs Test Type

- **Test Level**: WHEN to test (component, system, acceptance)
- **Test Type**: WHAT ASPECT to test (functional, performance, security)

### 9. Entry Criteria vs Exit Criteria

- **Entry Criteria**: Conditions BEFORE starting
- **Exit Criteria**: Conditions BEFORE stopping

### 10. Test Basis vs Test Object

- **Test Basis**: Documents dùng để design tests (requirements, specs)
- **Test Object**: Thing being tested (software, system)

---

## Abbreviations (Viết tắt) thường dùng

| Viết tắt  | Đầy đủ                                              | Tiếng Việt                                   |
| --------- | --------------------------------------------------- | -------------------------------------------- |
| **ATDD**  | Acceptance Test-Driven Development                  | Phát triển dẫn dắt bởi test chấp nhận        |
| **BDD**   | Behavior-Driven Development                         | Phát triển dẫn dắt bởi hành vi               |
| **BVA**   | Boundary Value Analysis                             | Phân tích giá trị biên                       |
| **CI/CD** | Continuous Integration/Continuous Delivery          | Tích hợp liên tục/Phân phối liên tục         |
| **CTFL**  | Certified Tester Foundation Level                   | Chứng chỉ tester cấp nền tảng                |
| **DoD**   | Definition of Done                                  | Định nghĩa hoàn thành                        |
| **DoR**   | Definition of Ready                                 | Định nghĩa sẵn sàng                          |
| **EP**    | Equivalence Partitioning                            | Phân vùng tương đương                        |
| **ISTQB** | International Software Testing Qualifications Board | Hội đồng chứng chỉ kiểm thử phần mềm quốc tế |
| **OAT**   | Operational Acceptance Testing                      | Kiểm thử chấp nhận vận hành                  |
| **QA**    | Quality Assurance                                   | Đảm bảo chất lượng                           |
| **QC**    | Quality Control                                     | Kiểm soát chất lượng                         |
| **SDLC**  | Software Development Lifecycle                      | Vòng đời phát triển phần mềm                 |
| **SUT**   | System Under Test                                   | Hệ thống đang được kiểm thử                  |
| **TDD**   | Test-Driven Development                             | Phát triển dẫn dắt bởi test                  |
| **UAT**   | User Acceptance Testing                             | Kiểm thử chấp nhận người dùng                |
| **UI**    | User Interface                                      | Giao diện người dùng                         |
| **UX**    | User Experience                                     | Trải nghiệm người dùng                       |

---

## Cách học thuật ngữ hiệu quả

### 1. Flashcards

Tạo flashcards (dùng Anki hoặc Quizlet):

- **Front**: Thuật ngữ tiếng Anh
- **Back**: Định nghĩa + Ví dụ thực tế

### 2. Active Recall

Thay vì đọc lại, tự hỏi:

- "Boundary Value Analysis là gì?"
- "Khác biệt giữa Verification và Validation?"

### 3. Spaced Repetition

Ôn lại theo lịch:

- Ngày 1: Học
- Ngày 2: Ôn lại
- Ngày 7: Ôn lại
- Ngày 30: Ôn lại

### 4. Use in Context

Sử dụng trong câu:

- "I will use Equivalence Partitioning to design test cases for the login form"
- "The Severity is Critical but Priority is Low"

### 5. Teach Others

Giải thích thuật ngữ cho người khác bằng tiếng Việt.

---

## Priority Học

### Must Know (K1 - Nhớ)

40 thuật ngữ CƠ BẢN NHẤT - học trước:
Test, Testing, Testware, Defect, Error, Failure, Bug, Test Case, Test Suite, Test Plan, Coverage, Quality, QA, QC, Verification, Validation, Black-box, White-box, Functional, Non-functional, Static, Dynamic, Component Testing, Integration Testing, System Testing, Acceptance Testing, Manual Testing, Automation, Pass, Fail, Expected Result, Actual Result, Requirement, SDLC, Agile, Waterfall, Tester, Developer, Stakeholder, Review

### Should Know (K2 - Hiểu)

80 thuật ngữ QUAN TRỌNG - học sau khi nắm K1:
Tất cả thuật ngữ đánh dấu **(K2)** trong glossary trên

### Must Apply (K3 - Áp dụng)

20 thuật ngữ CẦN THỰC HÀNH:
EP, BVA, Decision Table, State Transition, Statement Coverage, Branch Coverage, Test Plan, Test Case, Defect Report, Priority, Severity, Risk Level, Entry Criteria, Exit Criteria, Test Estimation, etc.

---

## Next Steps

- 📚 **Bắt đầu học**: [Module 1.1 - Testing là gì?](giai-doan-1-nen-tang/module-1.1-testing-la-gi.md)
- 📖 **Full Glossary**: Tham khảo [ISTQB Glossary v4.6.2](../glossary.md) để tra cứu chi tiết

---

**Tips**: Print glossary này ra và đặt bên cạnh khi học. Mỗi khi gặp thuật ngữ mới, highlight và làm flashcard ngay!

**Ngày cập nhật**: November 2025
**Version**: 1.0.0
**Based on**: ISTQB Standard Glossary v4.6.2
