# TEAM · Track 5 · Day 02

- **Tên nhóm:** Nhóm Số Năm
- **Lớp:** K5-L3 · Track 5

## Thành viên và phân công

Phân công theo bảy vai trong [hồ sơ CaseCo](docs/handouts/01-ho-so-caseco.md#bảy-vai-trong-phiên-hội-đồng).

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Vai trong phiên họp | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | iat-123 | Trần Văn Tài | 2A202603506 | Chủ tịch hội đồng (Trưởng văn phòng governance) | Điều hành phiên họp, đặt câu hỏi làm rõ các tín hiệu leo thang, tổng hợp ý kiến và xác nhận kết luận riêng cho hai phần A/B. |
| 2 | doanlong9304 | | | Trưởng Marketing | Trình bày mục tiêu, phạm vi sử dụng dữ liệu và lợi ích dự kiến của MKT-07; giải trình và bổ sung phương án theo yêu cầu của phiên họp. |
| 3 | daothithuphuong-1801 | Đào Thị Thu Phương | 2A202603457 | Trưởng khối Vận hành (owner dữ liệu chuyến đi) | Làm rõ mục đích sử dụng dữ liệu chuyến đi, tác động đến hành khách và trách nhiệm xử lý khiếu nại; góp ý các điều kiện kiểm soát. |
| 4 | CapybaraSlayer96| Đoàn Xuân Duy Bảo | 2A202603858 | Steward dữ liệu chuyến đi | Giải thích ý nghĩa và chất lượng các trường dữ liệu; nêu giới hạn của dữ liệu và cách kiểm tra danh sách khách được lựa chọn. |
| 5 | duhocsinh4to10 | | | DPO (nhân sự bảo vệ dữ liệu cá nhân) | Đối chiếu yêu cầu pháp lý, phạm vi đồng ý và nghĩa vụ đánh giá tác động; chỉ rõ căn cứ và những thông tin cần xác minh. |
| 6 | nguyenkhoinguyen07122005-cpu| | | Trưởng Data Engineering (custodian) | Đánh giá khả năng thực hiện; đề xuất phân quyền, ghi log, kiểm soát xuất dữ liệu và cơ chế dừng hoặc thu hồi truy cập. |
| 7 | ngocsangnguyen| | | Quan sát viên | Ghi ý chính theo từng lượt phát biểu, các tín hiệu leo thang và diễn biến thảo luận; hỗ trợ rà soát hai biên bản, bảng RACI và phiếu chấm nháp. |

## INDIVIDUAL

Mỗi thành viên ghi một việc cụ thể mình đã đóng góp và một điều học được. Bài reflection cá nhân nộp riêng trên LMS.

### iat-123 · Chủ tịch hội đồng (Trưởng văn phòng governance)

- **Phần tôi đã đóng góp:** Trong vai Chủ tịch hội đồng, tôi mở phiên, đọc nghị trình hồ sơ MKT-07 và nhắc lại quy chế bốn tầng quyết định trước khi mời Marketing trình bày. Tôi tách hồ sơ thành hai phần A và B để xem xét riêng, mời lần lượt từng thành viên làm rõ các điểm còn thiếu, rồi đối chiếu bốn tín hiệu leo thang cho từng phần. Cuối phiên, tôi chốt kết luận cho từng phần: Phần A trả lại hồ sơ (biên bản 0002), Phần B từ chối phương án nhận 15.000 đồng/khách (biên bản 0003). Cả hai biên bản do Chủ tịch hội đồng dữ liệu ký, có người thực hiện và thời hạn cho từng điều kiện, và cùng ngày xem lại 14/12/2026.
- **Điều tôi học được:** Trước buổi này tôi nghĩ Chủ tịch chỉ điều hành cuộc họp rồi chốt duyệt hoặc không duyệt. Ở MKT-07, Marketing muốn duyệt cả hai phần ngay để triển khai từ 15/12, và tôi thấy nếu chỉ có hai lựa chọn đó thì rất khó chốt. Tôi hiểu ra quyết định còn có nhiều loại khác: Phần A được trả lại để bổ sung bằng chứng, Phần B bị từ chối phương án nhận tiền. Mỗi kết quả đều đi kèm điều kiện có người làm, có hạn và có ngày xem lại. Nhờ vậy, Chủ tịch không phải chọn giữa chiều theo kinh doanh và chặn hẳn, mà chỉ ra được cần bổ sung gì thì mới xét lại.

### nguyenkhoinguyen07122005-cpu · Trưởng Data Engineering (custodian)

- **Phần tôi đã đóng góp:** Trong vai Trưởng Data Engineering, tôi trình bày phương án kỹ thuật cho hai phần của MKT-07. Với Phần A, tôi đề xuất lọc khách theo tuyến và tần suất ngay trong quy trình nội bộ, chỉ đưa danh sách tối thiểu sang hệ thống gửi SMS, có giới hạn quyền truy cập, ghi log và kiểm soát việc xuất dữ liệu. Với Phần B, tôi nêu rõ hệ thống không tạo hoặc xuất danh sách thông tin cá nhân cho đối tác khi chưa có phương án được Hội đồng xem xét lại. Trong phần thảo luận, tôi đặt câu hỏi về cách kiểm chứng việc giới hạn quyền, ghi log, thu hồi truy cập và dừng xử lý; các ý này trở thành điều kiện số 3 giao cho Data Engineering trong cả hai biên bản 0002 và 0003.
- **Điều tôi học được:** Custodian là người làm và người được hỏi ý kiến (R hoặc C), không phải người ký (A): tôi biết hệ thống làm được gì và mất bao lâu, nhưng việc dữ liệu được dùng cho mục đích nào thì phải do owner hoặc chủ tịch hội đồng quyết. Một phương án kỹ thuật tốt (lọc trong công cụ, không xuất bảng thô) giúp giảm rủi ro, nhưng không thay thế được căn cứ pháp lý hay sự đồng ý của khách.

### CapybaraSlayer96 · Steward dữ liệu chuyến đi

- **Phần tôi đã đóng góp:** Trong vai Steward, tôi nêu ba giới hạn của dữ liệu chuyến đi cho cả hai phần của MKT-07: 7% số điện thoại sai định dạng; cờ "đồng ý nhận khuyến mãi" chỉ có từ 3/2026 và khoảng 55% khách đã bật nên tập khách thực tế chỉ bằng khoảng một nửa và mục tiêu tăng 10% cần tính lại; điểm đón, trả lặp lại có thể lộ nhà và nơi làm việc nên chỉ dùng nhãn tuyến trong SMS. Với Phần B, tôi chỉ ra cờ đồng ý chỉ cho phép công ty tự nhắn khách, không phải đồng ý chia sẻ tên, số điện thoại và ngày đón cho bên thứ ba, và ghép các trường này suy ra được lịch vắng nhà. Tôi đề nghị chưa xuất danh sách và chuyển lên Hội đồng. Điều kiện số 2 của biên bản 0002 giao cho Steward lập báo cáo kiểm tra danh sách: 100% số điện thoại đưa vào danh sách gửi đạt E.164, số không chuẩn hóa được thì gắn cờ và loại, trước 11/12/2026.
- **Điều tôi học được:** Steward quyết định nghĩa và chất lượng dữ liệu, không quyết việc dùng dữ liệu cho mục đích gì: phần đó thuộc owner hoặc Hội đồng. Một trường dữ liệu có sẵn (như cờ đồng ý) chỉ có giá trị đúng với mục đích nó được thu thập, nên "55% đã bật" không có nghĩa là 55% được phép dùng cho mục đích khác hoặc đưa ra ngoài.

### ngocsangnguyen · Quan sát viên

- **Phần tôi đã đóng góp:** Trong vai Quan sát viên, tôi ghi chép và tổng hợp ý chính của các vai khi thảo luận hồ sơ MKT-07, chú ý đến bằng chứng và các tín hiệu leo thang được nêu. Tôi hỗ trợ đối chiếu nội dung hai biên bản A/B với phần thảo luận, rà soát yêu cầu mỗi quyết định có đúng một chức danh ký, mỗi dòng RACI có đúng một A và các điều kiện có người thực hiện, thước đo, thời hạn, ngày xem lại cụ thể. Tôi cũng hỗ trợ ghi nhận những mục còn thiếu để nhóm bổ sung trước khi hoàn thiện bài.
- **Điều tôi học được:** Tôi học được cách xác định tầng quyết định dựa trên bốn tín hiệu leo thang và bằng chứng trong hồ sơ. Hai phần của cùng một đề xuất có thể cần thẩm quyền khác nhau. Tôi hiểu rõ hơn sự khác nhau giữa người thực hiện (R) và người chịu trách nhiệm quyết định (A), cũng như vai trò của owner, steward và custodian. Việc rà soát giúp tôi nhận ra rằng điều kiện phải kiểm chứng được và kết quả kiểm tra tự động chỉ phản ánh cấu trúc; nhóm vẫn cần giải thích tính phù hợp của quyết định.

### doanlong9304 · Trưởng Marketing

- **Phần tôi đã đóng góp:** Trong phiên hội đồng, tôi giữ vai Trưởng Marketing và trình bày hồ sơ MKT-07 gồm hai phần: gửi SMS khuyến mãi cho khách đi tuyến lặp lại và chia sẻ danh sách khách đi sân bay cho đối tác bảo hiểm. Tôi nêu rõ mục tiêu kinh doanh là tăng 10% chuyến lặp lại trong quý I/2027, cùng lý do muốn nhận tiền từ đối tác để bù chi phí khuyến mãi. Tôi chủ động đề xuất chỉ gửi SMS cho khách đã bật đồng ý và tạo phân khúc ngay trong công cụ SMS, không xuất dữ liệu thô. Sau phản biện của DPO, tôi rút yêu cầu nhận tiền ở Phần B, rồi cùng nhóm soạn hai biên bản 0002, 0003 và bảng RACI cho 5 quyết định.
- **Điều tôi học được:** Tôi hiểu rằng dùng dữ liệu trong công ty do owner của mảng quyết, còn đưa dữ liệu ra ngoài phải do hội đồng quyết, và mỗi quyết định chỉ có đúng một người ký. Có sự đồng ý của khách hàng vẫn chưa đủ, vì Luật 91/2025 cấm mua bán dữ liệu cá nhân nên nhận tiền theo đầu khách là không hợp lệ. Ngoài ra, một quyết định tốt cần có điều kiện kiểm tra được và ngày xem lại, chứ không chỉ dừng ở "duyệt" hay "không duyệt".

### daothithuphuong-1801 · Trưởng khối Vận hành (owner dữ liệu chuyến đi)

- **Phần tôi đã đóng góp:** Trong vai Trưởng khối Vận hành, owner dữ liệu chuyến đi, tôi nêu ý kiến của owner cho cả hai phần của MKT-07. Tôi đưa ra con số 40 khiếu nại về SMS quảng cáo không mong muốn trong tháng trước và đề nghị làm rõ nguyên nhân trước khi gửi thêm tin. Tôi yêu cầu Marketing nêu rõ mục đích, trường dữ liệu, người dùng và thời hạn dùng cho từng phần, đồng thời nhắc kiểm tra chất lượng dữ liệu để không chọn nhầm khách và kiểm tra kiểm soát truy cập. Trong phần thảo luận, tôi hỏi Vận hành cần theo dõi chỉ số nào, ai tiếp nhận khiếu nại và ai xử lý khi vượt ngưỡng. Các ý này thành điều kiện số 5 của biên bản 0002 (Marketing phối hợp Vận hành bổ sung quy trình xử lý khiếu nại, mỗi yêu cầu ngừng nhận tin có bản ghi xử lý) và điều kiện số 4 của biên bản 0003 (Vận hành phối hợp DPO và Data Engineering bổ sung dự thảo thỏa thuận về mục đích, quyền truy cập, thời hạn lưu trữ và xác nhận xóa dữ liệu, trước 12/12/2026). Trong bảng RACI, tôi giữ A ở dòng đổi hệ số cước theo tuyến và C ở hai dòng của MKT-07.
- **Điều tôi học được:** Owner quyết ai được dùng dữ liệu của mảng mình và dùng vào việc gì, nhưng chỉ trong phạm vi nội bộ và khi không có tín hiệu leo thang. Ở hồ sơ này, Phần A còn vấn đề pháp lý chưa xác minh và Phần B đưa dữ liệu ra ngoài, nên cả hai lên Hội đồng và chủ tịch ký, còn tôi là C. Là owner, tôi không được duyệt nhanh để giúp tăng trưởng rồi gánh rủi ro thay Marketing. Việc của tôi là đưa ra bằng chứng vận hành như số khiếu nại, rồi biến nó thành điều kiện kiểm tra được: có người chịu trách nhiệm, có chỉ số, có ngưỡng và có ngày xem lại.
