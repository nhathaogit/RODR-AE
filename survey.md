# RODR-AE · Khảo sát phạm vi và đề xuất thiết kế

Xem [baseline B1 theo problem.md](baseline.md) để biết cấu hình đề xuất sau khi đối chiếu thêm các hướng Instance Detection, HOI-DETR và phân đoạn toàn vật qua che khuất. Các phương án trong khảo sát là đối chứng nghiên cứu.

17/12/2026 · [Đặc tả](problem.md) · AI_22 · Bản phục vụ thiết kế và lập kế hoạch thực nghiệm

## Các hệ thống giải trực tiếp bài toán giám sát vật và người tương tác

**Công trình nên đọc đầu tiên là [Liao và cộng sự, 2017, tr. 20–25, Hình 6–8](https://www.tnt.uni-hannover.de/papers/data/1230/isprs-annals-IV-1-W1-19-2017.pdf) [26].** Hệ thống đăng ký vật từ ảnh nền ban đầu, phát hiện thay đổi, liên kết người, đối chiếu lại vật ở nơi khác và phát cảnh báo theo chuỗi sự kiện. Trong các nguồn đã kiểm tra, chưa tìm thấy một nghiên cứu đồng thời kiểm chứng cả hai đầu ra của §6 với đúng quy tắc §3–5. Điều này chưa đủ để khẳng định tính mới.

### Bản đồ các hệ thống gần nhất

Mỗi ô mô tả chức năng tìm thấy trong nguồn. Dấu “?” nghĩa là chưa xác minh được, kể cả khi sản phẩm có thể hỗ trợ. Cột cuối chỉ xét khôi phục đúng cá thể sau cảnh báo.

| Hệ thống | Chọn vật / vị trí | Quyết định lấy đi | Gắn người với vật | Quay lại |
|---|---|---|---|---|
| Liao và cộng sự [26] | Tự đăng ký vật nền và theo dõi đồ để lại | Phân biệt di chuyển và mang đi theo diễn biến người, vật | Người gần nhất, xác minh chủ và đối chiếu vật | Tìm lại vật ở nơi mới, đóng theo Z và τ chưa rõ |
| Damen & Hogg [27] | Xe đạp gửi trong bãi | Ghép lượt gửi và lấy, so người | Nhiều giả thuyết ghép người với xe | ? |
| Robust Detection [11] | Vùng thay đổi tĩnh | Phân loại thêm vào hoặc lấy khỏi nền | ? | ? |
| Intelligent Detection [28] | Thành phần tiền cảnh | Quy tắc dựa trên trọng tâm để phân biệt mất và bỏ lại | ? | ? |
| Dharmik và cộng sự [29] | Theo dõi đồ trong khu vực bằng CCTV | So sánh cấu trúc ảnh và phát hiện đối tượng | Có mục tiêu nhận diện người, quy tắc quy trách nhiệm chưa rõ | ? |
| Grab [30] | Hàng trên kệ có cảm biến | Sự kiện lấy và đặt hàng | Ghép tay người mua với hàng qua nhiều cảm biến | Đặt hàng lên kệ chưa chứng minh cùng cá thể |
| intuVision Object Taken [31], sản phẩm | Người dùng khoanh vùng bảo vệ | Báo lấy đi, có xử lý che tạm theo mô tả hãng | ? | Có tùy chọn cảnh báo khi đặt lại, xác minh ID chưa rõ |

Không nguồn nào trong bảng cung cấp đủ bằng chứng về lịch sử theo từng cặp với cả TOUCH, PICK_UP và OCCLUDE theo ngưỡng trên 50%. Đặc biệt, từ “registered” trong [26] là đăng ký tự động từ ảnh nền. “Replaced” trong [31] chưa cho biết thay bằng vật cùng mẫu có được chấp nhận hay không.

### Đọc sâu hệ thống gần nhất [26]

**Luồng xử lý.** Faster R-CNN phát hiện vật trên nền dài hạn ban đầu và đưa vào danh sách BO. Nhánh khác tìm vật đứng yên xuất hiện sau đó. Khi tiền cảnh phủ đáng kể vị trí đã lưu, hệ thống kiểm tra lại lớp và thay đổi hộp. Người gần nhất trở thành ứng viên. Với vật nền, người này bị đánh dấu nghi vấn trực tiếp. Với đồ được để lại, hệ thống so người hiện tại với chủ bằng đặc trưng CNN lấy từ 20 mẫu mỗi người. Sau đó hệ thống đối chiếu crop vật tĩnh mới với vật đã di chuyển. Khi khớp, hệ thống có thể giải thích là đổi vị trí. Khi người rời cảnh hoặc tới vùng ra mà chưa tìm lại vật, hệ thống có thể báo trộm [26, §2].

**Bằng chứng thực nghiệm.** Tách việc thử đồ bỏ lại trên ABODA khỏi các chuỗi tương tác trên SERD. Hình 6 mô tả một túi được chuyển lên bàn, chủ chuyển tiếp rồi người khác mang ra khỏi phòng. Hình 7 có hai túi bị tráo. Hình 8 trình bày lỗi ở khu vực công cộng. Bài còn ghi nhận hai video báo trộm sai khi người quen lấy túi hộ [26, §3]. Không suy ra khả năng khôi phục đúng vật theo Z từ việc tác giả nhận dạng đúng một chuỗi di chuyển.

| Ca theo problem.md | Khác biệt làm đổi kết quả | Sửa khi chuyển sang RODR-AE |
|---|---|---|
| Chủ tự mang vật đi | Xác minh chủ có thể cho phép hành động | Vẫn báo sau τ khi đủ OUT |
| Di chuyển sang bàn khác còn trong ảnh | Tìm lại được có thể kết luận chỉ di chuyển | Nếu ngoài Z đủ τ vẫn phải báo |
| Vật tự rơi | Không có người để theo dõi đến cửa | Nhánh vùng hoạt động cả khi danh sách người rỗng |
| Người đứng sau gần hơn người lấy | Ứng viên gần nhất có thể sai | Kiểm tra tay, chuyển động và quan hệ che cho nhiều ứng viên |
| Tráo vật rồi trả về | Cùng lớp, cùng vị trí có thể che giấu đổi cá thể | Đòi hỏi xác minh ID khi đóng, giữ No nếu mơ hồ |

**Điểm nên kế thừa** là hai danh sách vật trước và sau thay đổi cùng bước tìm lại vật ở vị trí mới. Với hệ thống này, danh sách thứ hai chỉ cung cấp ứng viên cho ID đã đăng ký. Không tự thêm vật vào registry. Mốc 30 giây trong [26] liên quan đến điều kiện bỏ lại đồ, không dùng làm τ xác nhận rời vùng.

### Những cách giải khác và giới hạn bằng chứng

**Ghép người gửi và người lấy [27].** Damen và Hogg duy trì nhiều giả thuyết gán theo chuỗi thay vì chốt ngay một người. Trong ba thí nghiệm tại bãi xe, ở ngưỡng 0,7, ứng dụng phát hiện trộm phát hiện 10/13 vụ dàn dựng với tỷ lệ dương giả 8,5%. Bốn ca dương giả liên quan đến chủ xe đổi quần áo [27, §5.3]. Đây là kết quả so người gửi với người lấy. Không thể đổi thành số cảnh báo sai mỗi giờ camera. Có thể mượn cách giữ nhiều giả thuyết khi hai tay giao nhau, chỉ xác nhận ở thời điểm đã có bằng chứng và ghi lại độ trễ.

**Phát hiện lấy khỏi nền [11,28,29].** [11] phân tích tiền cảnh để phân biệt vật thêm vào và lấy đi. [28] dùng trọng tâm của thành phần tiền cảnh làm tín hiệu phân loại. Trọng tâm đó có thể là tâm vùng nền vừa lộ, khác tâm hiện tại của vật gốc. [29] nêu so sánh cấu trúc và YOLO, nhưng phần kết quả chưa cho phép tái lập cách ghép đúng người lấy hoặc tính F1 theo đợt. Không dùng số accuracy phát hiện ảnh trong bài làm chỉ tiêu nghiệm thu. Ba hướng này phù hợp làm đối chứng khi A biến mất ở chỗ cũ nhưng vẫn có thể còn trong Z.

**Ai đã lấy món nào [30].** Grab theo dõi tư thế, liên kết chuyển động cánh tay và kết hợp camera, cân, RFID theo xác suất. Giá trị cho RODR-AE là phân rã quan sát thành người → tay → vật → sự kiện. Trong cấu hình một camera, cần thay bằng bằng chứng dịch chuyển độc lập của vật và cho phép bỏ ghép. Việc bỏ cảm biến làm thay đổi lượng thông tin quan sát được, nên phải đo lại trên ca che kín.

**Sản phẩm gần quy trình vận hành [31].** Hãng mô tả khoanh vùng nhiều vật, chịu được người đi ngang và cảnh báo lần hai khi đặt lại. Đây là căn cứ xây dựng thử nghiệm hộp đen. Cần kiểm tra riêng dịch trong vùng, dịch ra ngoài nhưng vẫn còn trong ảnh, thay vật cùng loại và che dài hơn τ. Chưa có kết quả kiểm chứng độc lập cho các ca này.

**Ranh giới với phân loại video trộm cắp.** Công trình năm 2025 [32] nghiên cứu nhận diện trộm bằng hai luồng đặc trưng không gian và thời gian. Chỉ từ phần mô tả công khai chưa xác minh được đầu ra theo từng object_id. Một video có thể chứa hai vật, một vật bị lấy đi và vật kia chỉ bị che. Một điểm trộm cho toàn clip không xác định được hai trạng thái đó.

### Thực nghiệm đầu cuối cần bổ sung trước A1–A7

| Đối chứng đề xuất | Cách chạy trên cùng video | Câu hỏi cần trả lời |
|---|---|---|
| E0 theo nghiệp vụ ban đầu [11,28] | Phát hiện mất tại vị trí gốc, so người gần nhất với người thực sự tương tác | Bao nhiêu lỗi do vật vẫn trong Z và bao nhiêu lỗi do gán nhầm người? |
| E1 phỏng theo [26] | Đăng ký vật nền, phát hiện thay đổi, ghép người gần nhất, tìm lại vật tĩnh toàn ảnh | Bước tìm lại cứu được bao nhiêu ca đổi chỗ và gây bao nhiêu nhầm lẫn khi tráo vật? |
| E2 theo RODR-AE | Giữ detector và ứng viên E1, thêm kiểm tra tâm, UNKNOWN, τ, xác minh khi đóng. Sau đó thay ghép gần nhất bằng kiểm tra tương tác | Tách cải thiện do logic vùng khỏi cải thiện do gán người |
| E3 theo [27,30] | Giữ E2, so chốt cặp ngay với giữ nhiều giả thuyết dựa trên tay và vật, chỉ dùng RGB | Giảm gán sai bao nhiêu khi hai người cùng với tay, phải chờ thêm bao lâu? |

Đây là các bản phỏng theo ý tưởng, chưa tái lập nguyên bản. Để so công bằng, báo riêng đầu ra nguyên thủy và bản chuyển đổi về chung quy tắc vùng. Không quy nhãn “trộm” thành PICK_UP. Với mô hình chỉ trả người gần nhất, đánh giá thứ hạng ứng viên, ghi “không hỗ trợ” ở nhãn thiếu. Chạy trên cùng các phiên, giữ nguyên detector khi đo đóng góp logic. Dùng Hình 6–8 của [26] làm kịch bản quay lại nếu chưa tiếp cận được video hoặc nhãn SERD. Không giả định bộ dữ liệu công khai hay có sẵn nhãn vùng.

## Kết luận cho nhóm triển khai

**Ưu tiên làm nhánh xác minh đúng vật và xác nhận vắng mặt trước khi huấn luyện mô hình tương tác.** Thử nghiệm đầu tiên nên dùng hai vật cùng mẫu, một người che camera và ba kết cục gồm giữ nguyên, đổi chỗ trong vùng, lấy đi. Ba video có thể giống hệt nhau đến lúc hết che. Quyết định trước thời điểm phân biệt được ba kết cục sẽ sai trên ít nhất một video.

Đề xuất dùng detector chung cho toàn ảnh, theo dõi người bằng ByteTrack, duy trì mẫu vật cố định, tìm lại ứng viên bằng đặc trưng ảnh và kiểm tra hình học. So sánh nền giúp phát hiện nơi cần kiểm tra. Bổ sung mask video, ước lượng thứ tự che và phân tích tay trên vùng có tương tác. Hai đầu ra dùng chung quan sát nhưng quyết định độc lập. Đây là giả thuyết thiết kế cần đo trên camera đích.

## Phạm vi và cách khảo sát

Câu hỏi nghiên cứu là phương pháp nào cung cấp được từng bằng chứng mà hệ thống online cần, ở đâu phải kết hợp nhiều phương pháp và khi nào ảnh RGB chưa đủ để kết luận?

- **PCC** — đối tượng gồm vật đã đăng ký và người xuất hiện trong video. Khái niệm gồm trạng thái vùng và ba loại tương tác theo §4–5. Bối cảnh là một camera cố định, suy luận chỉ dùng dữ liệu đến hiện tại. Giả định thiết kế ban đầu dùng một luồng RGB, chưa biết GPU, FPS hay kích thước tay trên ảnh.
- **Tìm kiếm** — tìm trên web ngày ghi ở đầu báo cáo, truy vấn tiếng Anh theo từng nhóm. Ưu tiên CVF Open Access, arXiv, trang nhà xuất bản và bản tác giả. Phụ lục ghép từng nguồn với truy vấn. Không đặt mốc năm dưới để giữ công trình nền tảng. Tìm bổ sung về drift, vật bị lấy và tương tác năm 2026 để kiểm tra giới hạn của các hướng mới.
- **Chọn và trích xuất** — giữ công trình mô tả cơ chế, bộ dữ liệu hoặc thước đo ánh xạ được vào một quyết định. Ưu tiên nguồn gốc, gộp trang mã nguồn trùng bài. Loại quảng cáo, bản kể lại và kết quả chỉ phát hiện đồ bỏ quên thiếu liên hệ với bài toán con. Nguồn ảnh tĩnh, dữ liệu ngoài miền và phương pháp cần tương lai chỉ có giá trị tham khảo thành phần. Đọc tiêu đề, tóm tắt và đoạn phương pháp có sẵn, đối chiếu đầu vào, đầu ra, khả năng áp dụng và ca phản ví dụ. Số trong ngoặc vuông trỏ tới phụ lục. Các lựa chọn tích hợp và dự đoán lỗi dưới đây là phân tích cho RODR-AE.
- **Giới hạn** — bản đồ chọn lọc gồm 24 nguồn kỹ thuật và hướng dẫn [25]. Một lượt tổng hợp, chưa sàng lọc độc lập hai người, chưa đọc toàn văn đồng đều, không lưu đủ số bản ghi loại để dựng lưu đồ PRISMA. Không tuyên bố tuân thủ đầy đủ PRISMA-ScR hay bao phủ toàn bộ công trình. Liên kết arXiv có thể là bản trước xuất bản, riêng [7] chỉ dùng như hướng thăm dò. Chưa chạy benchmark, chưa xác nhận tốc độ hay giấy phép triển khai. Không xếp hạng chéo AP, J&F, HOTA và F1 sự kiện.

Hai quy ước đã thống nhất cho §3 và §5 là tâm trên biên vẫn ở trong vùng và che khuất chưa đủ bằng chứng thì giữ trạng thái trước. Quy ước thứ hai áp dụng cả khi nhiều người cùng che.

## 1. Phát hiện và đăng ký

| Hướng | Thông tin thu được | Đánh đổi khi triển khai |
|---|---|---|
| YOLO theo gợi ý §2 hoặc RT-DETR [1] | Hộp và lớp, RT-DETR dùng dự đoán tập hợp end-to-end | Dễ dùng chung với phát hiện người nếu đủ lớp. Vật ngoài tập lớp hoặc quá nhỏ có thể không xuất hiện trong giao diện |
| Grounding DINO [2] | Hộp điều kiện theo mô tả ngôn ngữ | Mở rộng danh mục bằng từ khóa. Tên gọi, ngôn ngữ và đồ vật giống nhau làm thay đổi tập ứng viên |
| SAM 3 [3] | Phân đoạn theo khái niệm bằng văn bản hoặc ảnh mẫu, hỗ trợ video | Hữu ích khi muốn tìm nhiều vật cùng kiểu. Khái niệm có thể khớp nhiều cá thể |
| SAM 2 [4] | Mask theo prompt hộp hoặc điểm, truyền qua video | Giảm nền trong mẫu, đổi lại cần kiểm tra mask, đặc biệt với quai túi, vật mảnh và vật chồng nhau |

**Quyết định.** Chạy detector trong Z lúc đăng ký, hiển thị cả hộp lẫn mask để duyệt. Giữ B⁰ người dùng đã duyệt để mô tả vật và giữ nguyên vùng Z đã khoanh, kể cả khi mask được tinh chỉnh. Lưu đồng thời crop gốc, crop tách nền, mask và đặc trưng. Nếu có nhiều frame rõ trước kích hoạt, lấy thêm mẫu đã kiểm tra. Không giả định có ảnh bàn trống trước lúc đặt vật.

Đo tỷ lệ vật người vận hành muốn chọn có đề xuất hợp lệ, số ứng viên sai mỗi lần quét và thời gian duyệt. Thử detector mở khi nguyên nhân bỏ sót là thiếu lớp. Nếu vật quá nhỏ, thử crop Z ở độ phân giải nguồn trước khi đổi mô hình. Nếu chọn lớp mới bằng prompt, nhánh tìm lại cũng phải hỗ trợ lớp đó.

## 2. Theo dõi dài hạn

| Hướng | Ưu điểm | Điều kiện dễ hỏng |
|---|---|---|
| Ghép hộp qua thời gian [13,14] | Một lượt detector phục vụ nhiều vật, chi phí ghép dễ tách để đo | Hộp mất khi vật lọt trong tay, mã mới khi xuất hiện lại |
| Theo dõi một vật bằng tái phát hiện như Siam R-CNN [6] | Có thể tìm xa vị trí cuối, thích hợp kiểm thử mất dấu dài trên LTB35, LaSOT, OxUvA | Nhiều vật cùng kiểu tạo nhiều ứng viên cạnh tranh, cần kiểm soát chi phí theo số vật |
| Video Object Segmentation bằng SAM 2 [4] | Bộ nhớ streaming, có hình dạng để phân tích tiếp xúc | Mask sai có thể truyền sang các frame sau, vùng nhìn thấy bị co khi che |
| SAMURAI [5], xác minh và phục hồi bằng VLM [7] | Hướng đầu chọn bộ nhớ theo chuyển động, hướng sau kiểm tra lại khi nghi trôi | Chuyển động bất ngờ lúc cầm vật có thể trái dự đoán. Phải đo độ trễ và kiểm tra cách chọn frame của VLM |

**Đề xuất.** Khi ổn định, kiểm tra crop cục bộ và quét toàn ảnh định kỳ. Khi nền thay đổi, có người tiến gần hoặc độ khớp giảm, tăng tần suất detector và bật mask video. Khi mất dấu, khóa cập nhật mẫu, tìm cả trong Z và toàn ảnh. Không bỏ ứng viên ngoài Z. Với vật vừa mất dấu, thử đồng thời giả thuyết đứng yên và được mang đi. Dự đoán Kalman chỉ định hướng tìm kiếm.

Không lấy tâm phần mask còn lộ làm tâm hộp toàn vật. Ví dụ hộp thật theo chiều ngang là [550,650], tâm 600 nằm trên biên phải Z. Nếu nửa trái bị che, phần lộ có tâm 625. Dùng tâm đó sẽ khởi động nhầm bộ đếm. Khi sai số ước lượng tâm trải qua biên, trả về chưa rõ và đo riêng thời lượng chưa rõ sát biên. Không nới Z.

## 3. Xác minh cá thể và tái nhận dạng

Template matching theo tương quan chuẩn hóa là đối chứng rẻ ở vị trí và tỷ lệ ổn định. Nhược điểm dự kiến là nhạy với xoay, mặt khuất mới và nền giống nhau. DINOv2 [8] cung cấp đặc trưng thị giác dùng lại được. DELG [9] kết hợp biểu diễn toàn cục và cục bộ cho truy hồi ảnh. Áp dụng hai tầng cho vật giám sát là đề xuất chuyển miền, chưa có bằng chứng từ hai bài rằng chúng phân biệt được hai sản phẩm giống hệt trên camera này.

1. Chuẩn hóa vector, tính s(i,k) = max cosine(a,xₖ) trên các mẫu a đã duyệt của vật i. Dùng điểm toàn cục lấy danh sách ngắn.
2. Kiểm tra lại chi tiết cục bộ như logo, vết xước và bố cục điểm khớp. Đối chiếu với mẫu âm cùng loại. Với vật trơn ít điểm, ghi thiếu bằng chứng cục bộ.
3. Ghép một-một giữa registry và ứng viên, cho phép bỏ ghép bằng cột rỗng. Yêu cầu cả điểm tuyệt đối lẫn khoảng cách tới đối thủ gần nhất theo cả hàng và cột. Kiểm tra lại nếu hai track dùng chung một detection.
4. Giữ mẫu gốc bất biến. Chỉ bổ sung góc nhìn khi quan sát rõ và quỹ đạo liên tục. Hiệu chỉnh riêng điều kiện đóng cảnh báo sau gián đoạn vì nhận nhầm sẽ kết thúc một cảnh báo thật.

Khi đủ dữ liệu, so sánh đặc trưng đóng băng với metric learning dùng cặp cùng vật khác góc và khác vật cùng mẫu. Chia tập theo cá thể vật lý. Đo tỷ lệ nhận nhầm tại cùng tỷ lệ tìm lại, số lần đổi ID và thời gian phục hồi. Hai vật không có dấu hiệu phân biệt sau tráo kín là giới hạn quan sát. Giữ trạng thái cũ, hiển thị thời điểm xác minh cuối và cân nhắc dấu nhận dạng nếu nghiệp vụ cho phép.

## 4. Vắng mặt trong toàn vùng

Nghiên cứu nền tĩnh [10,11] gần nhất với yêu cầu nghiệp vụ ban đầu. CDnet [12] hỗ trợ kiểm tra phân đoạn thay đổi. Bài toán còn thiếu sau bước này là kiểm tra mọi vị trí hợp lệ của **đúng cá thể**.

| Đối chứng | Giá trị | Phản ví dụ |
|---|---|---|
| Chênh lệch với ảnh đăng ký cố định | Giữ được mốc dài hạn, dễ xem ảnh sai khác | Đổi sáng, bóng đổ, tay đặt bên cạnh |
| Nền thích nghi nhanh và chậm | So sánh thay đổi ở hai thang thời gian | Vật đứng lâu hoặc khoảng trống mới có thể bị hấp thụ vào nền |
| Biên và mask tiền cảnh [11] | Bổ sung hình dạng để phân tích thêm vào hoặc lấy đi | Nền phía sau chưa từng lộ, vật ít tương phản |
| Tìm kiếm theo mẫu trên Z [6,8,9] | Kiểm tra được vật chuyển sang vị trí khác | Detector bỏ sót có hệ thống hoặc vật bị phủ kín |

**Đề xuất kiểm tra vắng mặt.** Tách bản đồ thay đổi khỏi bản đồ nhìn rõ. Kiểm tra ổn định camera bằng điểm nền ngoài vùng động, độ mờ, cháy sáng và vật cản kể cả ngoài lớp người. Quét ảnh quanh Z có lề đủ chứa hộp tâm trên biên, sau đó lọc theo tâm. Đánh dấu các vị trí có thể giấu vật theo dải kích thước và tư thế hợp lý. Nếu còn vùng mù đủ giấu vật, còn ứng viên mơ hồ, hoặc vật có thể khuất ngoài mép ảnh, chưa chứng nhận trống bằng nhánh này.

Chỉ đề xuất OUT theo vắng mặt khi chất lượng đạt, các vị trí khả dĩ đã được kiểm tra, không còn ứng viên hợp lý và có bằng chứng hỗ trợ như mặt bàn lộ rõ ở vị trí cũ. Kiểm nghiệm quy tắc trên video biết chắc vật còn trong Z. Nếu không đạt mức báo sai mong muốn, vô hiệu hóa nhánh vắng mặt cho cấu hình đó và báo rõ mất recall khi vật rời ảnh. Các lần bỏ sót liên tiếp có thể cùng nguyên nhân, không nhân xác suất như các phép thử độc lập.

Nếu xác minh duy nhất được vật bên ngoài, không cần chờ Z trống. Nếu hai vị trí đều có bằng chứng mạnh cho cùng ID, giải quyết xung đột trước khi dùng một trong hai. Đo riêng OUT do thấy vật ngoài và OUT do xác nhận trống.

## 5. Phát hiện và theo dõi người

ByteTrack [13] ghép tiếp các hộp điểm thấp với track còn thiếu, hữu ích khi người bị che một phần. Hộp yếu được dùng để duy trì quỹ đạo vẫn có thể sai vị trí tay. BoT-SORT [14] kết hợp chuyển động, ngoại hình và bù chuyển động camera. Nên so sánh bản có và không có Re-ID khi người mặc đồng phục giao nhau. Với góc cố định, đo lợi ích riêng của bù chuyển động. Bù được quỹ đạo người không đảm bảo Z còn đúng sau khi camera lệch.

**Đề xuất.** Lưu chuỗi hộp gốc theo thời gian. Lấy mọi người có tay vươn tới vật hoặc hình chiếu có thể che vật. Gắn bàn tay với cổ tay và khuỷu tay của từng skeleton bằng khoảng cách chuẩn hóa theo chiều dài cẳng tay cùng tính liên tục. Không loại người chỉ vì tâm hộp ở xa. Khi hai tay giao nhau và chưa phân giải được chủ tay, giữ bằng chứng nội bộ, chưa gán tên track. Đo HOTA và thành phần liên kết AssA [24] cùng tỷ lệ gán sai người trong từng sự kiện. Một lần đổi ID đúng lúc trao vật có thể phá cả lịch sử dù điểm theo dõi trung bình tốt.

## 6. OCCLUDE và thứ tự trước–sau

Ba đại lượng cần tách là mask người nhìn thấy, hình chiếu toàn vật nếu bỏ vật cản và thứ tự che tại phần giao. KINS [15] nghiên cứu amodal segmentation, InstaOrder [16] tách quan hệ che và thứ tự độ sâu. Depth Anything V2 [17] cung cấp ước lượng độ sâu đơn mắt. Chênh lệch độ sâu trung bình của hai hộp không quyết định bàn tay đang trước hay sau vật.

- **Vật còn tĩnh.** Chiếu mask rõ gần nhất về vị trí hiện tại sau kiểm tra căn chỉnh. Rẻ và giữ được mẫu số ngay khi che toàn phần. Rủi ro lớn nhất là tiếp tục dùng bóng hình cũ sau khi vật bị mang đi.
- **Vật chuyển động.** Thử truyền hình dạng theo chuyển động trước che và so với mô hình amodal [15]. Dữ liệu đường phố KINS khác miền đồ dùng trên bàn. Cần đánh nhãn toàn hình cục bộ để đo sai số mẫu số.
- **Thứ tự.** Dùng ranh giới nơi contour vật bị cắt, diễn biến mask qua thời gian và bộ phân loại quan hệ theo cặp [16]. Thử depth [17] làm tín hiệu phụ ở biên. Pixel vật bị che không cung cấp độ sâu trực tiếp của vật phía sau. Khi che toàn bộ, chỉ duy trì kết luận nếu có bằng chứng liên tục đủ định vị và xác định người che.

Tính riêng q cho từng người theo §5. Ví dụ S có 1.000 pixel, 500 pixel phía trước chưa đạt, 501 đạt nếu mask và thứ tự chắc chắn. Hai người che 350 và 300 pixel rời nhau có thể khiến vật khó thấy nhưng không ai đạt. Với tập giả thuyết mask và thứ tự phù hợp, thử dùng min(q) > 0,5 để xác nhận, max(q) ≤ 0,5 để loại, còn lại để chưa rõ. Đây là quy tắc bảo thủ phụ thuộc chất lượng tập giả thuyết, không phải khoảng tin cậy thống kê. Đo recall bị mất và lỗi người đứng sau. Không dùng 50% làm ngưỡng chứng nhận vùng trống.

## 7. TOUCH và tiếp xúc thật

| Phương pháp | Điểm mạnh | Phần còn thiếu |
|---|---|---|
| Cổ tay gần mask hoặc tay giao hộp | Lọc nhanh, dễ giải thích | Tay đi ngang trước vật vẫn thỏa |
| Phát hiện tay, trạng thái tiếp xúc và vật liên quan theo 100DOH [18] | Gắn tiếp xúc với tay và ứng viên vật | Phải đối chiếu lại object_id khi nhiều vật sát nhau |
| HOT [19] | Heatmap tiếp xúc và bộ phận cơ thể, kiểm tra vùng tiếp xúc tinh hơn | Một ảnh khó giải quyết chiều sâu và tính đứng yên |
| Hướng 3D với SHOW3D [20] | Dữ liệu hình học tay–vật để nghiên cứu trường hợp khó | Cần đánh giá độ phân giải và chênh lệch góc quay trước khi đầu tư tái dựng |

**Đề xuất.** Crop từ ảnh nguồn chứa tay, vật và ngữ cảnh cổ tay. Lấy đồng thời xác suất tiếp xúc, vị trí tiếp xúc gần contour vật và độ chắc chắn ghép tay–người–vật. Xác nhận theo cửa sổ quá khứ. Ước lượng mức đứng yên bằng phân vị cao của độ lệch điểm bám trên vật sau khử rung, chuẩn hóa theo đường chéo hộp tham chiếu. Kiểm tra thêm thay đổi hướng để tránh coi vật xoay quanh tâm là tĩnh. Học dung sai từ clip vật đứng yên bị chạm và clip rung nhẹ theo từng cỡ vật.

Tay lướt sát mặt trước, chạm mặt bàn cạnh vật và chạm vật khác trong cùng hộp là ba mẫu âm bắt buộc. Khi tay chỉ chiếm vài pixel, đo mức đồng thuận giữa người gán nhãn trước khi fine-tune. Tách đoạn không quan sát được tiếp xúc khỏi âm tính. TOUCH có thể đồng thời OCCLUDE nếu đủ bằng chứng độc lập.

## 8. PICK_UP và đồng chuyển động

RAFT [21] ước lượng optical flow dày giữa hai ảnh. ST-HOI và VidHOI [22] khai thác quan hệ người–vật trong video. Hướng đầu cho phép kiểm tra vận tốc từng vùng nhưng dễ lẫn chuyển động của tay vào vật. Hướng sau học ngữ cảnh rộng hơn nhưng nhãn hành động phải ánh xạ lại và cần kiểm tra mọi frame đầu vào. Theo §5, đẩy vật trên bàn cũng có thể đạt PICK_UP.

**Đối chứng có thể giải thích.** Sau bằng chứng tiếp xúc của đúng cặp, dùng các frame đã đến để tính vận tốc tay h và điểm bám vật o theo timestamp. Loại pixel tay khỏi mask vật trước khi tính flow. Ước lượng vector dịch chuyển vật bằng trung vị điểm nội vùng, so với quỹ đạo hộp. Không dùng chính vận tốc tay để điền vị trí vật rồi xác minh chúng cùng chuyển động.

- Kiểm tra độ dịch chuyển vật vượt nhiễu đứng yên. Với chuyển động tịnh tiến, tính cosine(h,o) và sai số ||h−o||/(||h||+||o||+ε) trên các mẫu đủ vận tốc. Cosine cao vẫn có thể đi kèm tốc độ rất khác.
- Yêu cầu đủ thời lượng đồng thuận và điểm tiếp xúc không trượt quá xa trong hệ tọa độ vật. Với xoay, so tay với chuyển động cục bộ tại điểm tiếp xúc thay vì tâm. Nếu không đủ điểm vật độc lập, để chưa rõ.
- Thử ba mức chi phí gồm sai phân quỹ đạo, flow thưa trên điểm bám và RAFT trên crop. Giữ phép biến đổi crop về hệ camera để cửa sổ bám theo tay không triệt tiêu chuyển động. Dùng cặp quá khứ–hiện tại, không làm mượt hai chiều.
- Mẫu âm khó gồm người rút tay khi vật tự rơi, hai người cùng di chuyển song song, camera rung và tay che kín vật. Khi một người trao vật cho người khác, kiểm tra tiếp xúc và chuyển động riêng từng cặp.

Đề xuất tách TOUCH cho đoạn đứng yên đã xác nhận và PICK_UP cho đoạn đồng chuyển động tiếp sau. Nếu chưa đủ bằng chứng cho đoạn tĩnh, không tự tạo TOUCH ngắn trước mọi PICK_UP. Lưu thời điểm bắt đầu quan sát và thời điểm hệ thống xác nhận riêng để đánh giá độ trễ. Quy ước phân đoạn này cần chốt trước gán nhãn.

## 9. Tổng hợp bằng chứng online

Máy trạng thái hữu hạn thể hiện trực tiếp §4 và dễ kiểm toán. Bộ lọc xác suất có thể duy trì nhiều giả thuyết vị trí khi thiếu quan sát, song prior chuyển động sai có thể trở nên quá tự tin. LSTR [23] minh họa cách dùng lịch sử dài và ngắn cho nhận diện hành động online. Chỉ nên thử mô hình thời gian học được ở tầng chấm bằng chứng khi có đủ đoạn gán nhãn. Giữ quy tắc cảnh báo xác định để kiểm thử độc lập.

~~~text
mỗi object_id khởi tạo y = Yes, start = rỗng
với mỗi quan sát ở t
    nếu có gián đoạn vượt dung sai thì xóa start
    nếu camera không hợp lệ hoặc định danh xung đột thì e = UNKNOWN
    nếu không, nếu xác minh duy nhất đúng vật thì e = kiểm tra tâm theo §3
    nếu không, nếu xác nhận được vắng mặt trên Z thì e = OUT
    còn lại e = UNKNOWN

    nếu e khác OUT thì xóa start
    nếu e khác UNKNOWN thì last_reliable = t
    nếu y là No và e là IN thì đóng một lần, y = Yes
    nếu y là Yes và e là OUT
        nếu start rỗng thì start = t
        nếu t − start ≥ τ thì mở một lần, y = No, xóa start
~~~

Khi e được tính từ hộp, tâm không chắc chắn sát biên cho UNKNOWN. Quãng gián đoạn hủy lần chờ ngay cả khi frame đầu sau gián đoạn cũng OUT. Frame bỏ qua vì tiết kiệm tính toán không tự tạo thêm bằng chứng. Chọn chu kỳ lấy mẫu và dung sai đồng thời, ghi cả khoảng ngừng xử lý do quá tải.

Ví dụ τ = 3 s, OUT từ 2 đến 4, UNKNOWN lúc 4,5, OUT trở lại từ 5 liên tục tới 8. Chỉ mở tại 8. UNKNOWN lúc 9 giữ No. Vật giống xuất hiện lúc 10 vẫn giữ No nếu mơ hồ. Đúng vật trở về trên biên lúc 11 đóng một lần.

Lịch sử chạy song song theo khóa (object_id, person_track_id, nhãn). Mở đoạn khi xác nhận, thêm hộp theo thời gian, để trống end khi còn diễn ra. Mặc định thử kết thúc ở mẫu dương cuối khi chuỗi bị đứt, không nối qua mất ID. Lưu thông tin về đoạn thiếu quan sát để đánh giá phân mảnh. Không gắn người cho cảnh báo bằng phép tìm gần nhất.

## 10. Kiến trúc thử nghiệm và chi phí

~~~text
Video + timestamp → kiểm tra chất lượng và căn chỉnh → detector chung
    ├─ registry + ứng viên toàn ảnh + mẫu → xác minh ID và tâm ─┐
    ├─ ảnh nền + vùng mù + tìm kiếm Z → kiểm tra vắng mặt ─────┴→ IN/OUT/UNKNOWN → y
    └─ track người + mask vật đã ghép ID
         ├─ mask người + thứ tự che + hình toàn vật → OCCLUDE ─┐
         └─ tay + tiếp xúc + chuyển động độc lập → TOUCH/PICK_UP ┴→ H
~~~

Dùng hàng đợi có timestamp, ghép các crop cùng frame thành batch. Kết quả đến muộn không được ghi đè trạng thái mới bằng dữ liệu cũ. Ghi lý do quyết định, chất lượng, điểm ghép và phiên bản mẫu để truy lỗi. Giới hạn lưu crop người theo nhu cầu kiểm định, dùng mã trong phiên.

Ước lượng tải trung bình bằng tổng tần suất gọi từng mô-đun nhân thời gian xử lý mỗi lượt. Với N vật và P người, xét hết có N×P cặp. Ghi số cặp sau lọc và recall cặp thật bị loại. So sánh chi phí quét toàn ảnh dùng chung với crop riêng khi nhiều vật dùng chung Z. Đo p50/p95 độ trễ từ nhận frame đến xuất kết quả, FPS xử lý, frame rơi, VRAM đỉnh và tuổi quan sát gần nhất ở tải bình thường lẫn nhiều người cùng tới. Không suy tốc độ hệ thống từ FPS một detector.

## 11. Dữ liệu, kiểm thử và quyết định đầu tư

| Nguồn | Thử được | Cần bổ sung trên camera đích |
|---|---|---|
| LTB35, LaSOT, OxUvA theo [6] | Mất dấu và tái xuất hiện | Vật tráo cùng mẫu, Z chung và τ riêng |
| CDnet [12] | Thay đổi nền | ID vật gốc và điều kiện nhìn rõ toàn vùng |
| MOT theo [13,14,24] | Liên kết người | Đúng người trong khoảng tiếp xúc |
| KINS, InstaOrder [15,16] | Mẫu số amodal và quan hệ che | q theo người qua video, che kín và khi vật bị mang đi |
| 100DOH, HOT, SHOW3D [18–20] | Tay, vùng tiếp xúc, hình học | Camera xa, cỡ vật nhỏ và tiếp xúc không rõ |
| VidHOI [22] | Quan hệ theo thời gian | Quy tắc đứng yên và đồng chuyển động riêng của §5 |

**Thu dữ liệu.** Quay đủ mười ca §7 và đoạn dài không sự kiện. Với mỗi bối cảnh, thay đổi ánh sáng, kích thước vật theo pixel, mật độ người và độ dài che. Thêm các cặp đối chứng cùng diễn biến trước lúc hết che. Tách train, validation và test theo phiên, camera và cá thể trong khả năng dữ liệu. Với một camera chỉ báo cáo tổng quát hóa theo phiên. Không tách ngẫu nhiên frame liền kề.

**Nhãn.** Ghi sự thật vật lý nếu có thể qua kịch bản hoặc góc phụ chỉ dùng gán nhãn, đồng thời ghi bằng chứng nhìn được từ camera đầu vào. Hai người đánh nhãn độc lập tập con khó, đối chiếu sai biệt về ID, thời điểm và q quanh 50%. Tách không biết sự thật khỏi biết sự thật nhưng không nhìn thấy. Giữ ca thứ hai để đo giới hạn quan sát. Lưu riêng khung toàn vật, mask lộ, mask ước lượng toàn hình, ID người, tay, đoạn nhãn và khoảng camera lỗi.

**Đánh giá.** Dựng cảnh báo chuẩn bằng máy trạng thái chạy trên bằng chứng gán nhãn. Ghép một-một cùng vật bằng tổng tIoU lớn nhất sau lọc ngưỡng, với tIoU là độ dài giao chia độ dài hợp. Đo thêm sai lệch thời điểm mở và đóng vì một cảnh báo rất dài có thể che lỗi trễ. Với đoạn chưa đóng, cắt tại cuối phiên khi tính tIoU và đánh dấu chưa quan sát được kết thúc. Ánh xạ track người qua chuỗi hộp trước khi ghép tương tác cùng vật, người và nhãn. Thử độ nhạy tIoU 0,3/0,5/0,7 trên validation, cố định quy tắc trước test.

Báo cáo precision, recall, F1 theo đợt, báo sai/giờ camera, báo lặp, đóng nhầm, độ trễ từ lúc rời thật và từ lúc quan sát được, phần trễ vượt τ. Với tương tác, báo cáo từng nhãn, nhầm người phía sau, phân mảnh và nhầm TOUCH/PICK_UP. Đo tỷ lệ UNKNOWN, chuỗi UNKNOWN dài nhất và recall trên toàn bộ sự kiện để tránh hệ thống đạt precision cao bằng cách luôn từ chối. Báo số ca và khoảng bất định bằng bootstrap theo phiên nếu đủ phiên độc lập.

| Thử nghiệm | Giữ cố định và thay đổi | Tiêu chí chọn |
|---|---|---|
| A0 | Nhãn chuẩn đưa thẳng vào logic §3–5 | Đúng cả 10 ca, thêm tâm 600/601, q 50/50,1%, mất hình sát τ |
| A1 | Cùng detector, so mẫu pixel với DINOv2 rồi thêm khớp cục bộ | Giảm đóng nhầm tại cùng recall tìm lại |
| A2 | Cùng ID, so thay đổi tại vị trí cũ, quét Z, quét Z có kiểm tra vùng mù | Giảm báo sai khi dịch trong Z, đo bỏ sót khi rời ảnh |
| A3 | Cùng detector, thêm SAM 2 rồi bộ nhớ theo chuyển động | Giảm trôi sau che trên mỗi mức tải |
| A4 | Giữ hộp phát hiện, thay ByteTrack bằng BoT-SORT | Giảm sai người và đổi ID khi giao nhau |
| A5 | Mask tĩnh, thêm thứ tự che, thêm depth, thay bằng amodal | Giảm nhầm người phía sau và sai q gần ngưỡng |
| A6 | Khoảng cách tay, thêm contact, thêm quỹ đạo, thêm flow, sau cùng thử mô hình thời gian | F1 từng nhãn và độ trễ xác nhận ở cùng ngân sách |
| A7 | Thay từng mô-đun bằng nhãn chuẩn trong toàn hệ thống | Ước lượng phần lỗi có thể giảm nếu cải thiện mô-đun đó |

A1–A6 có đối chứng cố ý thiếu bằng chứng, chỉ dùng đo đóng góp. Chạy lại toàn hệ thống sau lựa chọn vì lỗi các tầng phụ thuộc nhau. Chốt Z và τ theo nghiệp vụ rồi hiệu chỉnh ngưỡng mô hình trên validation. Nếu chưa có chi phí báo sai và bỏ sót, trình bày đường đánh đổi thay vì tự đặt chỉ tiêu nghiệm thu.

**Thứ tự triển khai.** A0 → A1–A2 → A3–A5 → A6 → A7. Nếu A1 thất bại cả khi hộp chuẩn, ưu tiên dữ liệu nhận dạng hoặc dấu vật. Nếu A2 không thể phân biệt vùng trống và vùng bị che, cải thiện góc nhìn trước khi tăng τ. Nếu A6 thất bại cả khi biết đúng người và vật, kiểm tra độ phân giải tay trước khi huấn luyện mô hình video lớn.

## Phụ lục · Nguồn và truy vấn

Mỗi dòng gồm liên kết công trình hoặc hướng dẫn và cụm tìm kiếm đã dùng. Các số tương ứng với trích dẫn trong bài.

1. [DETRs Beat YOLOs on Real-time Object Detection](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhao_DETRs_Beat_YOLOs_on_Real-time_Object_Detection_CVPR_2024_paper.pdf#page=2) — `RT-DETR end to end real time object detection CVPR openaccess`
2. [Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection](https://arxiv.org/abs/2303.05499) — `Grounding DINO open set arxiv`
3. [SAM 3: Segment Anything with Concepts](https://arxiv.org/abs/2511.16719) — `SAM 3 concept video arxiv`
4. [SAM 2: Segment Anything in Images and Videos](https://arxiv.org/abs/2408.00714) — `SAM 2 streaming memory video arxiv`
5. [SAMURAI: Adapting Segment Anything Model for Zero-Shot Visual Tracking with Motion-Aware Memory](https://arxiv.org/abs/2411.11922) — `site:arxiv.org SAMURAI motion memory tracking`
6. [Siam R-CNN: Visual Tracking by Re-Detection](https://openaccess.thecvf.com/content_CVPR_2020/papers/Voigtlaender_Siam_R-CNN_Visual_Tracking_by_Re-Detection_CVPR_2020_paper.pdf#page=6) — `long term tracking evaluation LTB35 re detection arxiv`
7. [When Trackers Fail: VLM-Guided Verification and Recovery for Robust Video Object Segmentation](https://arxiv.org/abs/2610.15929) — `2026 CVPR video object segmentation SAM 2 failure drift tracking`
8. [DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193) — `site:arxiv.org DINOv2 learning robust visual features`
9. [Unifying Deep Local and Global Features for Image Search](https://arxiv.org/abs/2001.05027) — `instance retrieval DELG local global arxiv`
10. [Detection of stationary foreground objects: A survey](https://www.sciencedirect.com/science/article/pii/S1077314216300972) — `removed object detection surveillance background subtraction stolen objects stationary foreground survey`
11. [Robust Detection of Abandoned and Removed Objects](https://rogerioferis.com/publications/SMCC-Abandoned.pdf#page=1) — `stolen object detection surveillance edge background abandoned removed object detection pdf`
12. [CDnet 2014: An Expanded Change Detection Benchmark Dataset](https://www.porikli.com/mysite/pdfs/porikli%202014%20-%20CDnet%202014%20An%20Expanded%20Change%20Detection%20Benchmark%20Dataset.pdf#page=1) — `CDnet 2014 change detection benchmark openaccess`
13. [ByteTrack: Multi-Object Tracking by Associating Every Detection Box](https://arxiv.org/abs/2110.06864) — `ByteTrack arxiv multi object`
14. [BoT-SORT: Robust Associations Multi-Pedestrian Tracking](https://arxiv.org/abs/2206.14651) — `site:arxiv.org BoT SORT robust associations`
15. [Amodal Instance Segmentation With KINS Dataset](https://openaccess.thecvf.com/content_CVPR_2019/papers/Qi_Amodal_Instance_Segmentation_With_KINS_Dataset_CVPR_2019_paper.pdf#page=1) — `KINS amodal segmentation CVPR openaccess`
16. [Instance-Wise Occlusion and Depth Orders in Natural Scenes](https://openaccess.thecvf.com/content/CVPR2022/papers/Lee_Instance-Wise_Occlusion_and_Depth_Orders_in_Natural_Scenes_CVPR_2022_paper.pdf#page=1) — `occlusion ordering InstaOrder openaccess`
17. [Depth Anything V2](https://arxiv.org/abs/2406.09414) — `site:arxiv.org Depth Anything V2`
18. [Understanding Human Hands in Contact at Internet Scale](https://openaccess.thecvf.com/content_CVPR_2020/papers/Shan_Understanding_Human_Hands_in_Contact_at_Internet_Scale_CVPR_2020_paper.pdf#page=1) — `100DOH hands contact Shan CVPR openaccess`
19. [Detecting Human-Object Contact in Images](https://openaccess.thecvf.com/content/CVPR2023/papers/Chen_Detecting_Human-Object_Contact_in_Images_CVPR_2023_paper.pdf#page=1) — `HOT human object contact detection body image CVPR openaccess`
20. [SHOW3D: Capturing Scenes of 3D Hands and Objects in the Wild](https://openaccess.thecvf.com/content/CVPR2026/papers/Rim_SHOW3D_Capturing_Scenes_of_3D_Hands_and_Objects_in_the_CVPR_2026_paper.pdf#page=1) — `2026 CVPR hand object interaction contact third person video dataset`
21. [RAFT: Recurrent All-Pairs Field Transforms for Optical Flow](https://arxiv.org/abs/2003.12039) — `RAFT optical flow arxiv`
22. [ST-HOI: A Spatial-Temporal Baseline for Human-Object Interaction Detection in Videos](https://arxiv.org/abs/2105.11731) — `site:arxiv.org video human object interaction detection VidHOI ST-HOI`
23. [Long Short-Term Transformer for Online Action Detection](https://arxiv.org/abs/2107.03377) — `online action detection LSTR arxiv`
24. [HOTA: A Higher Order Metric for Evaluating Multi-Object Tracking](https://arxiv.org/abs/2009.07736) — `HOTA tracking metric arxiv`
25. [Scoping — PRISMA statement](https://www.prisma-statement.org/scoping) — `PRISMA ScR checklist prisma statement`

**Lượt bổ sung về hệ thống đầu cuối.** Tổng hai lượt gồm 30 nguồn kỹ thuật, một hướng dẫn và một trang sản phẩm. Đã xem nội dung bài [26,27,29], tóm tắt hoặc trích đoạn [28,30,32] và mô tả hãng [31]. Cụm tìm kiếm dưới đây đã giản lược toán tử.

26. [Security Event Recognition for Visual Surveillance](https://www.tnt.uni-hannover.de/papers/data/1230/isprs-annals-IV-1-W1-19-2017.pdf) — `theft abandoned object owner pickup surveillance luggage tracking`
27. [Associating People Dropping off and Picking up Objects](https://dimadamen.github.io/DamenHoggBMVC07.pdf) — `video surveillance detecting object theft person taking object guarding selected object camera museum research`
28. [Intelligent Detection of Missing and Unattended Objects in Complex Scene of Surveillance Videos](https://ntut.elsevierpure.com/en/publications/intelligent-detection-of-missing-and-unattended-objects-in-comple/) — `missing object detection video surveillance selected object occlusion theft paper`
29. [Deep Learning Based Missing Object Detection and Person Identification](https://3ciencias.com/wp-content/uploads/2023/01/art-4-3c-tecnologia-ed42-vol11-n2-Deep-Learning-based-missing-object-Detection-and-Person-Identification-An-application-for-Smart-CCTV-1.pdf) — `missing object detection and person identification CCTV 3ciencias pdf`
30. [Grab: Fast and Accurate Sensor Processing for Cashier-Free Shopping](https://arxiv.org/abs/2001.01033) — `Grab fast accurate sensor processing cashier free shopping associate customer item hand keypoints pick up put back pdf`
31. [intuVision • Object Taken](https://intuvisiontech.com/events/object-taken) — `video surveillance user selected object theft detection protected region object person interaction camera stolen object tracking`
32. [Fine-grained temporal–spatial cues for theft recognition in surveillance videos](https://www.nature.com/articles/s41598-025-27031-8) — `theft object surveillance stationary item surveillance user-defined ROI occlusion stolen monitoring dataset 2025 camera protected item research`
