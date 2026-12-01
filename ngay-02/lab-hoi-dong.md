# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm 5 · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | iat-123 |
| Trưởng Marketing | doanlong9304 |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | daothithuphuong-1801 |
| Steward dữ liệu chuyến đi | CapybaraSlayer96 |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | duhocsinh4to10 |
| Trưởng Data Engineering (custodian) | nguyenkhoinguyen07122005-cpu |
| Quan sát viên | ngocsangnguyen |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): Tôi xin mở phiên hội đồng dữ liệu hôm nay. Nghị trình có một hồ sơ là MKT-07 do trưởng khối Marketing đề xuất. Anh/chị ấy muốn duyệt cả hai phần trong hôm nay và triển khai từ 15/12.

    Phần A, dùng trong công ty: gửi SMS khuyến mãi cho khách đi tuyến lặp lại, dùng điểm đón, điểm trả, giờ đi và số điện thoại. Mục tiêu là tăng 10% chuyến lặp lại trong quý I/2027.

    Phần B, đưa ra ngoài: gửi tên, số điện thoại và ngày đón của khách đi sân bay từ 2 lần/tháng cho một đối tác bảo hiểm du lịch. Đối tác trả 15.000đ cho mỗi khách.

    Nhắc lại quy chế bốn tầng: Steward quyết định nghĩa và chất lượng dữ liệu. Owner quyết ai được dùng dữ liệu của mình, dùng cho việc gì. Hội đồng dữ liệu quyết chính sách, chia sẻ ra ngoài và phân xử giữa các owner, chủ tịch ký. Ban chỉ đạo quyết ưu tiên, ngân sách và các tranh chấp còn lại, CEO ký. Mỗi phần hôm nay sẽ có đúng một người ký. Mời trưởng khối Marketing trình bày.

- **Trưởng Marketing** (trình bày hai phần của đề xuất): 
    - Phần A: gửi SMS khuyến mãi cho khách đi tuyến lặp lại, để đạt KPI tăng 10% chuyến lặp lại trong quý I/2027.
    - Phần B: gửi danh sách khách đi sân bay cho đối tác bảo hiểm, đối tác trả 15.000đ/khách để bù chi phí khuyến mãi.

    Xin duyệt cả hai phần để triển khai từ 15/12. Marketing cam kết chỉ gửi cho khách đã đồng ý. Khi DPO nêu luật cấm bán dữ liệu thì rút yêu cầu nhận tiền ở Phần B.

- **Steward** (dữ liệu có dùng được không): Phần A: SMS khuyến mãi theo tuyến hay đi (dùng trong công ty)

    Tôi trả lời câu hỏi dữ liệu này có dùng được không. Dùng được một phần, có ba điểm cần lưu ý.

    Một, 7% số điện thoại sai định dạng. Số nào không chuẩn hoá được về E.164 thì gắn cờ và loại khỏi danh sách nhắn, không xoá.

    Hai, trường 'đồng ý nhận khuyến mãi' chỉ có từ tháng 3/2026, và khoảng 55% hành khách đã bật. Khách chưa bật hoặc đi trước thời điểm đó thì không có căn cứ để nhắn. Vì vậy phạm vi thực tế chỉ khoảng một nửa tập khách mục tiêu, và mục tiêu tăng 10% chuyến lặp lại cần tính lại theo con số này.

    Ba, điểm đón và trả lặp lại có thể lộ địa chỉ nhà và nơi làm việc. SMS chỉ nên dùng nhãn tuyến, không ghi địa chỉ cụ thể vào nội dung tin. Điểm đón, điểm trả cũng không xuất ra ngoài công cụ SMS.

    Phần B: danh sách khách đi sân bay cho đối tác bảo hiểm (đưa ra ngoài)

    Với phần này, dữ liệu kỹ thuật dùng được nhưng nên dừng ở khâu pháp lý.

    Một, cùng 7% số điện thoại sai định dạng. Đối tác trả 15.000 đồng mỗi khách, nên danh sách sai số là sai cả tiền lẫn uy tín.

    Hai, cờ 'đồng ý nhận khuyến mãi' chỉ cho phép công ty nhắn khách về khuyến mãi của chính công ty. Cờ này không phải đồng ý chia sẻ tên và số điện thoại cho bên thứ ba. Vậy 55% đã bật không có nghĩa là 55% được phép đưa ra ngoài.

    Ba, bộ dữ liệu gồm tên, số điện thoại và ngày đón của khách đi sân bay từ 2 lần mỗi tháng. Ghép lại thì biết ai vắng nhà vào những ngày nào, nên đây là rủi ro lộ thông tin, không chỉ là chuyện chất lượng.

    Đề nghị của tôi là chưa xuất danh sách ra ngoài. Hồ sơ nên chuyển lên hội đồng, vì chia sẻ ra ngoài thuộc quyền hội đồng. DPO cần trả lời về căn cứ pháp lý và đánh giá tác động trước. Steward chỉ xác nhận chất lượng dữ liệu.

- **DPO** (căn cứ pháp lý cho từng phần): Phần A (SMS khuyến mãi nội bộ): Dùng dữ liệu chuyến đi cho mục đích mới (marketing) nên cần thông báo, xin sự đồng ý của hành khách, đánh giá tác động xử lý dữ liệu và kiểm tra xem lịch sử chuyến đi có phải dữ liệu nhạy cảm theo Nghị định 356/2025 không.

    Phần B (Gửi danh sách khách đi sân bay cho đối tác bảo hiểm với giá 15.000đ/khách): Nhấn mạnh đây là hành vi mua bán dữ liệu cá nhân, bị cấm theo Luật 91/2025 (không chỉ dừng ở việc "cần xin đồng ý").

- **Data Engineering** (phương án kỹ thuật): Về kỹ thuật, với phần A, nhóm Data Engineering có thể xây dựng quy trình lọc khách hàng theo tuyến và tần suất di chuyển, sau đó cung cấp danh sách tối thiểu cần thiết cho hệ thống gửi SMS. Cần giới hạn quyền truy cập, ghi log và kiểm soát việc xuất dữ liệu.

    Với phần B, hệ thống hiện không nên tạo hoặc xuất danh sách thông tin cá nhân để chuyển cho đối tác. Nếu Marketing muốn tiếp tục hợp tác, cần xây dựng một phương án khác không vi phạm quy định về dữ liệu cá nhân và phải được Hội đồng xem xét lại.

- **Owner (trưởng khối Vận hành)** (ý kiến của owner): 
    - Đã có 40 khiếu nại về SMS quảng cáo không mong muốn; cần làm rõ nguyên nhân.
    - Làm rõ mục đích, trường dữ liệu, người sử dụng và thời hạn sử dụng cho từng phần A/B.
    - Kiểm tra chất lượng dữ liệu, tránh chọn nhầm khách.
    - Xác minh yêu cầu pháp lý và khả năng kiểm soát truy cập.
    - Xác định người xử lý khiếu nại, chỉ số theo dõi, ngưỡng hành động và ngày xem lại.

- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): Chúng ta xem xét riêng từng phần A và B. Tôi mời các thành viên làm rõ những điểm còn thiếu trước khi chốt.

    Long: Với phạm vi khách thực tế đủ điều kiện, mục tiêu tăng 10% chuyến lặp lại có cần điều chỉnh không? Phương án B thay đổi cụ thể thế nào sau đề xuất rút yêu cầu nhận tiền?

    Bảo: Nhóm sẽ kiểm tra số điện thoại và tiêu chí chọn khách bằng cách nào? Bằng chứng nào cho thấy danh sách đáp ứng yêu cầu?

    Đạt: Những nhận định pháp lý nào đã được xác minh? Đề nghị dẫn điều, khoản từ tài liệu luật và chỉ rõ hồ sơ còn thiếu.

    Nguyên: Các biện pháp giới hạn quyền, ghi log, thu hồi truy cập và dừng xử lý có thể thực hiện, kiểm chứng như thế nào?

    Phương: Từ 40 khiếu nại đã nêu, Vận hành cần theo dõi chỉ số gì? Ai tiếp nhận khiếu nại và ai hành động khi vượt ngưỡng?

    Với từng phần, nhóm xác định tín hiệu leo thang nào có hoặc không có? Chi tiết nào trong hồ sơ chứng minh? Mời các thành viên nêu lựa chọn và lý do.

- **Chủ tịch chốt:** Phần A ở tầng Hội đồng dữ liệu tại thời điểm họp do phạm vi đồng ý và yêu cầu đánh giá tác động còn chưa được xác minh. Kết quả là **Trả lại hồ sơ**, do **Chủ tịch hội đồng dữ liệu** ký biên bản 0002. DPO và Marketing bổ sung bằng chứng trước 10/12/2026; steward báo cáo kiểm tra danh sách trước 11/12/2026; các nội dung kiểm thử và bổ sung còn lại hoàn thành trước 12/12/2026. Chưa triển khai SMS theo đề xuất này.

    Phần B ở tầng Hội đồng dữ liệu do đưa dữ liệu ra ngoài và vấn đề pháp lý của cơ chế đổi danh sách lấy tiền. Kết quả là **Từ chối** phương án nhận 15.000 đồng/khách, do **Chủ tịch hội đồng dữ liệu** ký biên bản 0003. Marketing nộp phương án sửa đổi trước 10/12/2026; DE xác nhận kiểm soát luồng xuất trước 11/12/2026; DPO và các bên hoàn thiện hồ sơ cần thiết trước 12/12/2026. Không tạo hoặc chuyển danh sách theo phương án bị từ chối.

    Ngày xem lại cả hai hồ sơ là **14/12/2026**. Hoàn thành các điều kiện bổ sung chưa tự động cho phép gửi SMS hoặc chia sẻ dữ liệu. Quan sát viên đối chiếu kết luận này với hai biên bản và bảng RACI.

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`; tầng: Hội đồng dữ liệu; kết quả: Trả lại hồ sơ; người ký: Chủ tịch hội đồng dữ liệu; ngày xem lại: 14/12/2026.
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`; tầng: Hội đồng dữ liệu; kết quả: Từ chối phương án nhận 15.000 đồng/khách; người ký: Chủ tịch hội đồng dữ liệu; ngày xem lại: 14/12/2026.

Hai phần cùng tầng trong hồ sơ hiện tại nhưng có căn cứ leo thang khác nhau: A còn vấn đề pháp lý chưa xác minh; B có việc chuyển dữ liệu ra ngoài và cơ chế đổi danh sách lấy tiền. Việc dùng SMS nội bộ không mặc nhiên thuộc Hội đồng; khi các vấn đề được xác minh, phải đối chiếu lại với thẩm quyền của Owner.

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | C | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | R |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | A | C |  | R | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | C | C |  | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

RACI áp dụng cho phạm vi hồ sơ tại phiên họp 01/12/2026. Dòng SMS phản ánh việc hồ sơ hiện đang được Hội đồng trả lại để bổ sung. R ở hai dòng MKT-07 bao gồm việc hoàn thiện hồ sơ, kiểm thử và thực hiện quyết định dừng hoặc chặn xuất dữ liệu; chỉ triển khai sử dụng khi có quyết định cho phép. Hai dòng đầu giả định thay đổi trong phạm vi đã giao cho từng owner; nếu thay đổi tiêu chuẩn chung hoặc phát sinh tranh chấp giữa các owner thì phải xem lại thẩm quyền.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 1 | Đã phân tích riêng bốn tín hiệu của A và B. Hiện cả hai ở Hội đồng với lý do khác nhau; căn cứ về phạm vi đồng ý của A còn chờ xác minh, cần đối chiếu lại thẩm quyền khi xem xét hồ sơ bổ sung. |
| Mỗi quyết định một người ký | 2 | Mỗi biên bản có đúng một chức danh tại mục A, phù hợp tầng quyết định. |
| Căn cứ pháp lý cho Phần B | 2 | Nêu điều, khoản và giải thích việc áp dụng; phân biệt phương án nhận tiền với phương án sửa đổi. |
| Điều kiện cho Phần A | 2 | Có ít nhất hai điều kiện ghi rõ người làm, chỉ số/ngưỡng, hạn và ngày xem lại cụ thể. |
| RACI 5 quyết định | 2 | Mỗi dòng đúng một A; thẩm quyền phù hợp phạm vi quyết định và các giả định đã ghi. |
| Tổng | 9/10 | |
