# RODR-AE · Đề xuất baseline B1 theo đặc tả

17/12/2026 · [Đặc tả gốc](problem.md) · [Khảo sát và các nguồn đánh số](survey.md)

## 1. Quyết định kiến trúc

Cả ba cấu hình dùng chính vùng quét Z ban đầu làm vùng cho phép chung. Lề ảnh dùng cho phát hiện chỉ mở rộng phần ảnh được xử lý. Mọi phép kiểm tra tâm vẫn dùng biên Z gốc.

**Chọn kiến trúc theo dõi vật từ mẫu đăng ký, kiểm chứng lại bằng phát hiện độc lập, chia kết quả thành hai nhánh quyết định song song.** B1 phải trả được cả trạng thái vùng và lịch sử ngay từ đầu. Chạy phần nền đơn lẻ hoặc chỉ lấy người gần nhất là đối chứng để đo lỗi. Các đối chứng E0–E3 trong khảo sát không phải các phiên bản đủ chức năng.

Mục tiêu lựa chọn theo thứ tự là đáp ứng §1–8, có thể kiểm tra từng bằng chứng, dùng được trọng số có sẵn để đo mốc ban đầu, rồi mới tối ưu tốc độ. Giả định thử nghiệm một camera RGB cố định, chưa chốt GPU, kích thước vật, danh sách lớp và FPS. Online ở đây nghĩa là tại t chỉ dùng dữ liệu đến t. Tốc độ xử lý kịp luồng là một phép đo riêng. Chưa có cơ sở xếp một cấu hình là tốt nhất trên dữ liệu đích.

| Chức năng | B1-Full chọn | Lý do chọn và điều kiện đổi |
|---|---|---|
| Đề xuất vật và người | RTMDet-Ins-m, COCO, 640, ảnh toàn cảnh và crop Z lúc đăng ký | Một detector có cả hộp và mask người. Đổi sang detector mở nếu thiếu lớp, thử tăng độ phân giải khi thiếu pixel |
| Bám vật đã chọn | SAM 2.1 Hiera Small, prompt hộp ban đầu, chỉ truyền xuôi | Lấy mask vật theo thời gian, kiểm lại bằng detector. Thử SAMURAI nếu trôi sau che |
| Xác minh và tìm lại | DINOv2 ViT-S/14 đóng băng, cosine trên crop tách nền, kiểm tra điểm cục bộ và ghép một-một | Mốc dễ phân tích. Thử IDOW hoặc WALDO khi nhầm vật cùng loại dù đã có hộp tốt |
| Kiểm tra vắng mặt | Ảnh tham chiếu cố định + sai khác đã bù sáng + kiểm tra vùng mù và tìm kiếm toàn Z | Có thể chỉ ra lý do từ chối. Không tự học đè lên vật bị lấy |
| Theo dõi người | ByteTrack trên hộp người, gắn lại mask theo detection gốc | Không cần huấn luyện Re-ID người. So với BoT-SORT khi đổi ID |
| Gắn tay và phát hiện tiếp xúc | RTMPose-m cho cổ tay, khuỷu tay + HOI-DETR cho liên kết tay–vật trực tiếp | Pose xác định chủ tay, HOI xác định đối tượng. Thử 100DOH làm đối chứng |
| Che khuất | Mask toàn vật từ lần rõ cuối + mask người + kiểm tra thứ tự trước sau theo diễn biến biên | Phù hợp vật đứng yên. Thử SAMVAS khi vật đổi hình chiếu trong lúc bị che |
| Đứng yên và đồng chuyển động | Lucas–Kanade thưa trên điểm vật và tay, kiểm tra thuận nghịch, so với hộp | Dễ phát hiện thiếu điểm. Thử RAFT [21] trên crop nếu đủ chi tiết mà flow thưa thất bại |
| Tổng hợp | Máy trạng thái riêng từng vật + bộ ghi đoạn theo từng bộ ba | Kiểm thử được các điều kiện biên, không cần học lại quy tắc đã cho |

## 1.1. Ba cấu hình của B1

**B1-Full** là tên dùng trong tài liệu này cho B1-Research. **B1-Lite** hướng tới thiết bị biên có GPU. **B1-Edge** hướng tới chạy trực tiếp trên camera có NPU. Cả ba dùng cùng registry, hình học, điều kiện xác nhận, lịch sử và 10 ca kiểm thử. Chỉ thay cách thu thập bằng chứng và lịch suy luận. Cấu hình nhẹ vẫn phải trả đủ hai đầu ra.

| Thành phần | B1-Full | B1-Lite | B1-Edge |
|---|---|---|---|
| Vai trò | Mốc đối chiếu chất lượng trên GPU máy chủ | Giảm tải trên GPU biên | Xử lý cục bộ trong camera |
| Phát hiện người và vật | RTMDet-Ins-m | RTMDet-Ins-s | Detector nano INT8 |
| Bám vật | SAM 2.1 Hiera Small | Optical flow và truyền mask | Optical flow thưa, định vị lại bằng detector |
| Xác minh cá thể | DINOv2-S + ORB/RANSAC | DINOv2-S gọi định kỳ và khi nghi ngờ, giữ kiểm tra cục bộ | ORB + histogram màu + embedding MobileNetV3-Small |
| Nền | So với ảnh đăng ký có bù sáng | Như Full | Sai khác frame trong ROI để kích hoạt, giữ mốc đăng ký để xác minh |
| Người | ByteTrack | ByteTrack | ByteTrack |
| Xác định tay | RTMPose-m và hộp tay từ HOI-DETR | RTMPose-s, lấy crop quanh cổ tay và vật | Detector tay khi cần, bỏ pose toàn thân |
| Tiếp xúc | Liên kết trực tiếp HOI-DETR | Bộ phân loại tiếp xúc nhẹ cần phát triển | MobileNetV3 trên crop tay–vật |
| Che khuất | Mask vật từ lần rõ cuối, SAM và mask người | Truyền mask, làm mới bằng RTMDet-Ins-s | Phân đoạn nhẹ khi cần và mask tham chiếu |
| Chuyển động | Lucas–Kanade | Lucas–Kanade | Lucas–Kanade thưa trên ROI |
| Quyết định | FSM từng vật + lịch sử từng cặp | Như Full | Như Full |

### B1-Full · Mốc đối chiếu chất lượng

Đo bản chạy đầy đủ trên từng mẫu trước, sau đó đo riêng ảnh hưởng của lịch thích ứng. Sơ đồ chi tiết ở §3 và các lựa chọn mô hình ở §2 áp dụng cho Full. Full là đối chứng, nhãn chuẩn vẫn lấy từ [kế hoạch dữ liệu](datasets.md).

~~~text
RTMDet-Ins-m + SAM 2.1 → ứng viên và mask → DINOv2-S + ORB → ID và tâm
  ID + quan sát toàn Z + nền → bằng chứng vùng → FSM → y
  ID + ByteTrack + RTMPose-m + HOI-DETR + mask + flow → đoạn tương tác → H
~~~

### B1-Lite · GPU biên

~~~text
RTMDet-Ins-s → hộp và mask rõ → truyền mask bằng flow → kiểm tra độ tin cậy
  Mất điểm / nghi trôi / đến kỳ → phát hiện lại + DINOv2-S → xác minh ID
  ID + tâm + nền + độ rõ Z → FSM → y
  ByteTrack + RTMPose-s → crop tay–vật → phân loại tiếp xúc + flow ─┐
  Mask người + hình toàn vật + thứ tự che ─────────────────────────┴→ H
~~~

Khởi tạo mask bằng instance segmentation khi đăng ký. Làm mới ở frame rõ, khóa cập nhật khi che hoặc bất định. Bộ phân loại mới phải phân biệt chạm trực tiếp với tay lướt qua, chạm bàn hoặc chạm vật bên cạnh. Đề xuất kiểm tra trên Hands23 và các crop CCTV đã duyệt. Gọi DINOv2 ít hơn giảm tải tính toán trung bình, nhưng trọng số vẫn chiếm bộ nhớ nếu mô hình thường trú.

### B1-Edge · NPU trong camera

~~~text
CPU: kiểm tra hình + sai khác ROI + quét định kỳ
  → detector nano INT8 → ByteTrack + flow thưa
  ├─ ORB + màu + embedding → ID + tâm + kiểm tra vùng trống → FSM → y
  ├─ phân đoạn nhẹ + mask tham chiếu → xác định người che ────────┐
  └─ detector tay → ghép người → MobileNetV3 tiếp xúc + flow ────┴→ H
~~~

ROI gồm vùng cho phép và vùng quanh vị trí vật đang bám, kể cả ngoài Z. Quét toàn ảnh định kỳ và khi phục hồi để tìm vật đã rời ROI. Sai khác giữa hai frame có thể về 0 ngay khi vật đã bị lấy, nên không dùng tín hiệu này để kết luận vật còn hay mất. Đăng ký cần lưu mask rõ của vật. Nhánh phân đoạn nhẹ phải tạo được mask vật và tách đúng người khi nhiều người chồng nhau.

Khi bỏ pose toàn thân, đề xuất ghép tay theo mask người, hướng chuyển động và tính liên tục của track. Nếu hai người cùng có thể là chủ tay, chưa ghi TOUCH hoặc PICK_UP. Màu chỉ hỗ trợ sàng lọc, không đủ đóng cảnh báo. Khi thiếu chi tiết để xác minh vật, giữ trạng thái đã xác nhận. Ba rủi ro cần đo riêng là nhận nhầm vật sau che, gán nhầm tay và bỏ sót chạm ngắn.

## 1.2. Lịch suy luận thích ứng

Điều phối theo từng vật. Chia sẻ lượt phát hiện toàn ảnh và ByteTrack giữa các vật. Khi nhiều vật cần xử lý cùng lúc, gộp crop nếu phần cứng cho phép. Idle, Active và Recovery là chế độ tính toán, độc lập với Yes/No.

| Chế độ | Khi nào dùng | Việc thực hiện và điều kiện chuyển |
|---|---|---|
| Idle | Vật ổn định, ít thay đổi | Kiểm tra nền, chất lượng ảnh và xác minh định kỳ. Có thay đổi, người tiếp cận hoặc vật tự di chuyển thì chuyển Active. Mất căn cứ về ID thì chuyển Recovery |
| Active | Nghi có tương tác, vật di chuyển hoặc đang chờ đủ τ | Tăng tần suất detection và flow. Bật nhánh tay cho cặp ứng viên, nhánh che khi hình chiếu giao nhau. Khi ổn định và đã xử lý xong lần chờ thì về Idle. Khi mất dấu thì vào Recovery |
| Recovery | Mất dấu, che, nghi đổi ID hoặc tìm vật trở lại | Khóa mẫu, tìm toàn ảnh và kiểm tra toàn Z. Duy trì quan sát người và tương tác còn đủ căn cứ. Trở lại Active hoặc Idle sau xác minh. Nếu xác nhận trống, tiếp tục kiểm tra thời gian OUT và tìm vật quay lại |

Ví dụ thử đầu vào 25 FPS. Kiểm tra nền và timestamp ở mỗi frame. Khởi điểm cho detector là 5–10 lượt/s, tăng khi cảnh thay đổi. ByteTrack cập nhật theo detection, dự đoán giữa các lượt. Chạy flow trên ROI cần thiết đến 25 lượt/s. Ở Full thích ứng, bật SAM khi cần bám mask, HOI-DETR khi có cặp ứng viên. Lite và Edge kích hoạt các mô-đun thay thế tương ứng. Đây là lịch thử, chưa phải tốc độ đã đạt.

**Không dùng lại bằng chứng cũ để cộng τ.** Frame chủ động bỏ qua không tạo quan sát mới. Chỉ xét mở cảnh báo tại mẫu OUT đáng tin mới, kiểm tra khoảng cách với mẫu trước theo dung sai đã hiệu chỉnh. UNKNOWN thực sự hoặc mất tín hiệu hủy chuỗi chờ như §3.3. Khi giảm tần suất phải đo cả độ trễ kích hoạt và recall tương tác ngắn. Không được tắt nhánh vùng vì không có người.

## 1.3. Ngân sách tài nguyên dự kiến

| Đại lượng | Full | Lite | Edge |
|---|---:|---:|---:|
| Tham số mạng học sâu | Ước tính 458–608 triệu | Mục tiêu 40–60 triệu | Mục tiêu 6–11 triệu |
| Dung lượng riêng trọng số FP16 | 916–1.216 MB | 80–120 MB | 12–22 MB |
| Dung lượng riêng trọng số INT8 | 458–608 MB | 40–60 MB | 6–11 MB |

Dùng MB thập phân, 2 byte/tham số FP16 và 1 byte/tham số INT8. Tổng Full phụ thuộc nhiều vào HOI-DETR, tạm ước tính 350–500 triệu tham số cho riêng mô hình này. Chưa đếm trực tiếp checkpoint. Các cột INT8 chỉ là phép quy đổi nếu lượng tử hóa được. Phải cộng activation, workspace, runtime, bộ đệm video, bộ nhớ tracking và dữ liệu từng vật khi tính bộ nhớ đỉnh.

**Ví dụ giới hạn trên camera.** Với giả định CPU ARM, NPU 1–2 TOPS INT8, ứng dụng có 256 MB và video 1080p 25 FPS, Lite có dự trù 40–60 MB trọng số INT8, 50–150 MB activation và workspace, 20–60 MB runtime, 15–40 MB bộ đệm và 10–30 MB tracking. Tổng 135–340 MB có thể vượt 256 MB. Cần kiểm tra toán tử DINOv2 và thời gian khi phải chuyển sang CPU. Đây là tình huống giả định, chưa xác nhận cấu hình camera thực tế.

| Mạng Edge | Triệu tham số mục tiêu | GFLOPs mục tiêu mỗi lượt |
|---|---:|---:|
| Detector nano | 2–3 | 2–5 |
| Phân đoạn nhẹ | 1–2 | 1–3 |
| Embedding cá thể | 1–2 | 0,1–0,3 |
| Phát hiện tay | 1–2 | 0,5–1 |
| Phân loại tiếp xúc | 1–2 | 0,1–0,3 |
| Tổng nếu mỗi mạng chạy đúng một lượt | 6–11 | 3,7–9,6 |

Tính tải theo tổng chi phí mỗi lượt nhân số lượt thực tế mỗi giây của từng mạng, kể cả số crop. Ví dụ nếu sau quy đổi thống nhất công cụ đo, một lượt xử lý tốn 8 GOP INT8 thì 10 lượt/s cần 80 GOP/s, bằng 8% đỉnh lý thuyết của NPU 1 TOPS. Không quy đổi trực tiếp GFLOPs sang TOPS để suy FPS. Đo riêng CPU, truyền dữ liệu, giới hạn nhiệt và tải khi nhiều người tương tác.

## 1.4. So sánh công bằng trước khi triển khai

1. Chạy Full trên mọi mẫu, sau đó Full thích ứng trên đúng phiên đó để tách lỗi do lịch gọi mô hình.
2. Chạy Lite và Edge với lịch chung ở các bước tương ứng, rồi tối ưu lịch riêng theo thiết bị. Giữ cùng video, registry, Z, τ, quy tắc gán nhãn và ghép sự kiện. Hiệu chỉnh ngưỡng riêng trên validation rồi khóa trước test.
3. Báo các metric §5 cho từng cấu hình và từng ca §4. Đo thêm RAM/VRAM đỉnh, p95, frame rơi, số lần gọi mỗi mạng và tỷ lệ thời gian từng chế độ theo số người, số vật. Đánh giá lại sau lượng tử hóa.
4. Chỉ chọn cấu hình triển khai sau khi kiểm tra cả hai đầu ra trên phần cứng đích. Chưa có checkpoint hoàn chỉnh cho Lite và Edge. Không dùng khoảng cách tay hay IoU hộp làm nhãn thay thế để đạt ngân sách.

## 2. Căn cứ lựa chọn công nghệ

Bổ sung cho [khảo sát](survey.md), tập trung vào so sánh cùng bảng kết quả, khả năng lấy checkpoint và sự tương ứng giữa đầu ra mô hình với bằng chứng cần thiết. Tìm trên arXiv, CVF và kho mã tác giả với các nhóm từ khóa “instance detection one shot same category absence”, “video amodal segmentation SAM2”, “hand object interaction detection contact state”, “RTMDet instance segmentation”, “MOT17 ByteTrack BoT-SORT”. Đây là lượt chọn công nghệ có chủ đích. Kết quả dưới đây do tác giả công bố. Các bài mới trên arXiv được xem như ứng viên, chưa tự tái lập.

### 2.1. Chọn backbone theo đúng đầu ra

- [RTMDet](https://arxiv.org/abs/2212.07784) và [bảng checkpoint chính thức](https://github.com/open-mmlab/mmdetection/tree/main/configs/rtmdet) cho thấy ở đầu vào 640, Ins-s đạt box/mask AP 44,0/38,7 và Ins-m đạt 48,8/42,1 trên COCO. Chọn m để ưu tiên chất lượng đầu vào khi chưa có giới hạn phần cứng. Đổi xuống s nếu p95 vượt ngân sách và recall vật nhỏ vẫn đạt. Điểm mask COCO không đo độ chính xác của q. So với RT-DETR phát hộp [1], Ins-m cung cấp luôn mask người cho nhánh che.
- [Bảng SAM 2.1 của Meta](https://github.com/facebookresearch/sam2#model-checkpoints) ghi J&F MOSE val / LVOS v2 lần lượt là Tiny 71,8/77,3, Small 73,5/78,3 và Base Plus 73,7/78,2. Small tăng 1,7 điểm MOSE so với Tiny và gần Base Plus trên hai bộ. Đây là lý do chọn Small. Không suy ra khả năng xác minh đúng vật khi quay lại từ J&F. [SAMURAI](https://arxiv.org/abs/2411.11922) cải tiến lựa chọn bộ nhớ theo chuyển động. So sánh bằng lỗi bám nhầm lúc vật đột ngột được cầm lên.
- [ByteTrack](https://arxiv.org/abs/2110.06864) báo cáo IDF1/HOTA 77,3/63,1 và [BoT-SORT](https://arxiv.org/abs/2206.14651) báo cáo 80,2/65,0 trên MOT17. Các cấu hình công bố không cô lập đóng góp của thuật toán ghép. Chọn ByteTrack làm mốc tối giản và chạy lại cả hai với cùng detection, cùng timestamp, chấm thêm lỗi gán sai người lúc giao tay. Nếu mục tiêu ưu tiên ID và đủ tài nguyên, BoT-SORT là đối chứng cần thử đầu tiên.

### 2.2. Tìm lại theo ảnh mẫu là bài toán Instance Detection

[IDOW](https://arxiv.org/abs/2503.00359) tách phát hiện ứng viên và đối sánh cá thể, chỉ ra đặc trưng nền tảng có thể cho recall tốt nhưng chưa tối ưu cho phân biệt cá thể. Tác giả dùng metric learning với mẫu gây nhầm và tổng hợp góc nhìn. [WALDO](https://arxiv.org/abs/2608.28216) đi sát hơn vào câu hỏi một ảnh mẫu, cảnh lộn xộn và khả năng trả lời vật vắng mặt. Đây là hai hướng nên ưu tiên khi cải tiến, trước khi thay một detector theo lớp bằng detector theo lớp khác.

B1 dùng [DINOv2](https://github.com/facebookresearch/dinov2) làm mốc không huấn luyện, không giả định vector tổng quát là bằng chứng đủ. Đánh giá trên hai bộ đầu vào gồm hộp chuẩn và hộp detector. Nếu lỗi chủ yếu ở hộp, xử lý đề xuất trước. Nếu lỗi vẫn cao với hộp chuẩn, thử học đối sánh kiểu IDOW. Nếu ảnh mẫu tốt nhưng tìm kiếm bỏ sót hoặc hay khẳng định có vật giữa các vật tương tự, thử WALDO trên cặp có mặt/vắng mặt. Điểm vắng mặt của một ảnh vẫn phải qua kiểm tra quan sát được ở §4.

### 2.3. Chọn bộ phát hiện liên kết tay–vật

[HOI-DETR](https://arxiv.org/abs/2606.17384) báo cáo cải thiện hơn 20 điểm phần trăm mAP trên Hands23 và FineBio so với các mốc tác giả sử dụng. [Kho tác giả](https://github.com/AhmadDarKhalil/HOI-DETR) có checkpoint epoch_5.pth và phân biệt vật tiếp xúc trực tiếp với tay và vật chịu tác động qua dụng cụ. B1 chỉ sử dụng liên kết trực tiếp. Đây là ưu điểm so với luật khoảng cách và là lý do thử trước [100DOH](https://github.com/ddshan/hand_object_detector). Chưa biết lợi thế còn giữ ở CCTV góc cao hay không. Không lấy mAP đó làm F1 TOUCH.

[RTMPose](https://arxiv.org/abs/2303.07399) cung cấp điểm khớp người. Dùng cổ tay và hướng cẳng tay để giải bài toán tay thuộc người nào khi nhiều người cùng xuất hiện. Hai mô hình vẫn không cho biết vật đứng yên hay đồng chuyển động. B1 phải đo chuyển động riêng.

### 2.4. Phần nào chưa có công nghệ đủ để kết luận trực tiếp?

[Nghiên cứu của Liao và cộng sự](https://www.tnt.uni-hannover.de/papers/data/1230/isprs-annals-IV-1-W1-19-2017.pdf) và hướng phân tích nền [11] hỗ trợ phát hiện thay đổi và tìm lại. Theo §4, mất dấu tại vị trí gốc vẫn chưa cho biết Z đã trống. [InstaOrder](https://openaccess.thecvf.com/content/CVPR2022/papers/Lee_Instance-Wise_Occlusion_and_Depth_Orders_in_Natural_Scenes_CVPR_2022_paper.pdf) tách thứ tự che khỏi thứ tự độ sâu. [SAMVAS](https://arxiv.org/abs/2612.04970) nghiên cứu truyền hình dạng toàn vật qua che khuất từ prompt ban đầu. Hình dạng dự đoán vẫn có thể sai và chưa chỉ ra người nào che. Trước khi tích hợp phải kiểm tra code đường suy luận chỉ đọc quá khứ. B1 tách hai nguồn sai số này để đo riêng.

## 3. Luồng dữ liệu và quyền quyết định

Sơ đồ dưới đây minh họa B1-Full. Lite và Edge thay các mô-đun thị giác theo §1.1. Trong §3.1–3.4, các bước nhắc tới SAM, DINOv2, skeleton hay HOI-DETR mô tả cách Full tạo bằng chứng. Điều kiện xác minh, cách xử lý thiếu bằng chứng và hai đầu ra áp dụng chung cho cả ba.

~~~text
Khoanh Z cố định → người duyệt B⁰ và mẫu A → registry
Video ≤ t → kiểm tra thời gian, góc nhìn và chất lượng
          ├─ RTMDet-Ins toàn ảnh → ứng viên vật + người có mask → ByteTrack
          ├─ SAM 2.1 từ mẫu → mask quan sát, điểm bám vật
          └─ tham chiếu nền → thay đổi, vùng chưa quan sát được

Ứng viên + mẫu + quỹ đạo → xác minh cá thể → hộp toàn vật / giả thuyết vị trí
    ├─ hộp + Z + kiểm tra vắng mặt → IN / OUT / UNKNOWN → FSM → y và nhật ký
    └─ vật + track người → thứ tự che, liên kết tay, chuyển động → các đoạn H
~~~

Hai nhánh chia sẻ bằng chứng quan sát. Việc mở cảnh báo không đợi nhận diện người. H vẫn cập nhật khi y = No hoặc bằng chứng vùng chưa rõ, kể cả ngoài Z. OCCLUDE chỉ là một nhãn có điều kiện riêng. Không có nhãn này cũng chưa chứng minh Z nhìn rõ.

### 3.1. Đăng ký, bám và phục hồi

1. Chỉ cho đăng ký vật do detector đề xuất trong Z và người dùng chọn khi rõ, đứng yên. Lưu object_id, t₀, B⁰, A, Z, τ theo §2. Giữ nguyên Z đã khoanh, hiển thị để duyệt. Mask prompt không được sửa B⁰. Lưu thêm ảnh toàn cảnh và mask rõ lúc đăng ký. Khởi tạo Yes, H rỗng, chưa cảnh báo.
2. Chạy detector toàn khung trên các mẫu thời gian dùng để đánh giá, bổ sung crop quanh Z khi cần kiểm tra vật nhỏ. SAM chỉ chạy từ frame đã đến. Giữ mẫu gốc bất biến. Khi bám trôi, ngừng dùng mask đó làm bằng chứng, tìm lại toàn ảnh rồi khởi tạo lại từ ứng viên đã xác minh. Không dùng dự đoán tracker để tự xác nhận ID.
3. Hợp nhất các đề xuất trùng của cùng một quan sát trước khi ghép. Lấy vector chuẩn hóa trên crop tách nền, tính cosine với mẫu. Kiểm tra điểm cục bộ bằng ORB và RANSAC khi có đủ họa tiết. Dùng liên tục quỹ đạo để hỗ trợ trong đoạn rõ. Ghép Hungarian có lựa chọn bỏ ghép, yêu cầu điểm tuyệt đối và cách biệt với đối thủ theo cả vật lẫn ứng viên. Với nhóm xung đột chưa phân biệt được, trả UNKNOWN cho các ID liên quan.
4. Sau gián đoạn, loại bằng chứng liên tục đã mất. Yêu cầu nhận dạng lại dựa trên chi tiết phân biệt hoặc đối sánh đã hiệu chỉnh trên mẫu âm khó. Không hạ ngưỡng vì ứng viên nằm đúng vị trí cũ. Đồ trơn, giống hệt nhau sau tráo kín có thể không xác minh được. Ghi tuổi quan sát cuối thay vì tự động đóng cảnh báo.

### 3.2. Thứ tự xét bằng chứng vùng

| Thứ tự | Điều kiện dừng | Kết quả |
|---|---|---|
| 1 | Mất hình, sai góc nhìn, quan sát không sử dụng được hoặc xung đột ID | UNKNOWN |
| 2 | Đúng vật, tâm hộp toàn vật xác định được | IN khi cả hai trục đạt công thức dưới đây, OUT nếu vi phạm ít nhất một trục |
| 3 | Định vị được vật nhưng tâm chưa đủ chắc để phân bên | UNKNOWN |
| 4 | Chưa tìm được vật, đã kiểm tra được toàn Z và xác nhận vắng mặt | OUT |
| 5 | Còn lại, kể cả tracker mất lâu | UNKNOWN |

Điều kiện trong vùng là tâm (cx, cy) nằm trong hoặc trên biên Z đã khoanh lúc đăng ký. Dùng tọa độ ảnh gốc chưa làm tròn. Không thay bằng IoU, tâm mask phần lộ hay bán kính tròn. Biên thuộc IN. Nếu vùng bất định của tâm nằm ở cả hai phía, chưa xác nhận. Z không đổi theo tracker. Khi thấy chắc vật ngoài Z, không buộc Z phải nhìn rõ.

**Cách thực hiện bước 4 trong B1.** Kiểm tra ảnh nền ngoài vùng động có còn căn chỉnh được và đo chất lượng cục bộ. So chênh lệch độ sáng đã chuẩn hóa và biên quanh mask gốc với ảnh đăng ký. Tìm bằng chứng bề mặt bên dưới lộ ra, chẳng hạn mất đường viền cũ và kết cấu nối tiếp mặt bàn quanh vật. Không giả định đã có ảnh nền trống. Quét detector và đối sánh mẫu trong Z có lề đủ để bao vật tâm trên biên. Kiểm tra cả đề xuất điểm thấp và thành phần thay đổi chưa giải thích được.

Lập mask vùng mù gồm người, vật cản khả dĩ, vùng ảnh bị cắt, mờ hoặc quá sáng. Thử dịch các mask vật theo kích thước và tư thế hợp lý quanh từng tâm khả dĩ trong Z. Nếu có vị trí mà phần lộ dưới mức có thể nhận dạng, hoặc có ứng viên chưa giải quyết, không kết luận trống. Dùng tích chập mask để tính nhanh diện tích có thể bị che theo tâm. Chỉ cho OUT khi đủ bằng chứng vị trí cũ đã trống, quét toàn vùng đạt chất lượng, không còn ứng viên và không có chỗ ẩn chưa loại trừ được. Kiểm định bằng clip vật vẫn còn trong vùng ở nhiều vị trí. Đây là quy tắc đề xuất có thể bỏ sót, đặc biệt khi nền phía sau chưa từng lộ hoặc vật thay đổi hình dạng.

### 3.3. Đồng hồ và cảnh báo

~~~text
Mỗi object_id có y = Yes, start = rỗng, alert = rỗng
Nếu phát hiện khoảng mất tín hiệu hoặc gap quá dung sai thì xóa start
Xét bằng chứng e tại timestamp t
    UNKNOWN → xóa start, giữ y và alert
    IN      → xóa start, nếu y = No thì đóng alert tại t, đặt y = Yes
    OUT     → nếu y = Yes
                  nếu start rỗng thì start = t
                  nếu t − start ≥ τ thì mở alert(start, t), đặt y = No, xóa start
              nếu y = No thì giữ nguyên
Chỉ cập nhật last_reliable khi e là IN hoặc OUT
~~~

Mẫu OUT đầu tiên sau khoảng trống có thể mở chuỗi chờ mới ngay tại t. Nếu bị gián đoạn trong cùng phiên, không khởi tạo lại y về Yes. Khi chuyển từ thấy vật ngoài sang xác nhận Z trống liên tục, cả hai là OUT nên giữ start. Không cộng thời gian chạy mô hình vào timestamp video. Ghi thêm thời điểm phát thực tế để đo trễ hệ thống. B1 dùng quy ước hủy đếm khi mất quan sát được đề xuất trong §4.

### 3.4. Lịch sử tương tác

- **Đề xuất cặp.** Với mỗi vật kể cả ngoài Z, xét mọi người có khả năng vươn tay tới hoặc che hình chiếu vật. Trong thử nghiệm đầu, giữ toàn bộ cặp khi đo độ bỏ sót của bộ lọc. Ghép box tay với skeleton theo cổ tay, hướng cẳng tay và lịch sử. Ghép vật trực tiếp của HOI-DETR với track vật theo vị trí và mask. Một tay mơ hồ giữa hai người hoặc hai vật không được ép ghép.
- **OCCLUDE.** Với vật tĩnh dùng mask rõ cuối đã căn chỉnh, với vật di chuyển truyền hình dạng theo điểm bám còn tin cậy. Xét pixel mask người đi vào vùng vật, nơi đặc trưng vật biến mất và biên người cắt contour vật theo thời gian. Chỉ tính phần xác nhận nằm trước. Khi che kín, giữ giả thuyết hình dạng nếu quá trình che liên tục còn đủ căn cứ về vị trí và người che. Không tiếp tục gán theo bóng cũ khi vật có thể đã bị mang đi. Tính q = diện tích giao giữa toàn hình vật dự kiến và phần người ở trước / diện tích toàn hình vật dự kiến. Mỗi người riêng biệt, chỉ ghi khi q > 0,5. Nếu có nhiều giả thuyết hợp lý, yêu cầu tất cả đều vượt ngưỡng. Không dùng điều kiện này cho quyết định vắng mặt.
- **TOUCH.** Có liên kết trực tiếp đáng tin của đúng tay với đúng vật, vị trí tay phù hợp biên hoặc bề mặt vật và vật đứng yên trong cửa sổ tiếp xúc. Đo độ dịch chuyển các điểm vật sau khử rung, kèm xoay và độ dịch chuyển tâm. Dùng dung sai từ cảnh vật tĩnh theo cỡ ảnh. Thiếu điểm không đồng nghĩa với tốc độ bằng không.
- **PICK_UP.** Sau tiếp xúc, cần bằng chứng vật chuyển động cùng tay trong một khoảng thời gian. Loại pixel tay và người khỏi điểm bám vật. Đo vận tốc hai phía theo timestamp, so hướng, sai số tốc độ tương đối và độ ổn định của điểm tiếp xúc. Nếu vật xoay, dùng điểm vật gần tay. Kiểm tra flow thuận nghịch chỉ giữa t trước và t hiện tại. Nếu không còn tín hiệu chuyển động độc lập của vật, không lấy chuyển động tay điền vào. Không đòi nâng lên hoặc rời Z.
- **Ghi đoạn.** Gộp liên tiếp theo (object_id, person_track_id, type). TOUCH có thể kết thúc rồi PICK_UP bắt đầu khi vật chuyển động. OCCLUDE có thể đồng thời với một nhãn khác. Đề xuất kết thúc ở mẫu dương cuối khi chuỗi đứt. Chỉ sau khi đủ bằng chứng mới xuất đoạn, có thể ghi thời điểm bắt đầu từ quan sát đã lưu, không sửa các kết quả đã phát ở quá khứ. Lưu riêng thời điểm xác nhận để đo trễ.

Đầu ra từng vật là object_id, in_zone dạng boolean và interactions. Mỗi đoạn có person_track_id, type, start_s, end_s để trống khi đang diễn ra và person_boxes theo time_s cùng bbox (cx,cy,w,h). Nhật ký cảnh báo lưu ID vật, thời điểm bắt đầu bằng chứng, mở và đóng. UNKNOWN cùng điểm mô hình chỉ là dữ liệu chẩn đoán nội bộ.

## 4. Kiểm tra đối chiếu §7 trước khi chọn phiên bản triển khai

Bảng này là **kết quả kỳ vọng**, chưa phải kết quả chạy hệ thống. Giả sử ban đầu Yes trừ hai ca cuối ghi riêng. Nhãn chỉ ghi khi đủ bằng chứng.

| Ca | Đầu ra vùng | Lịch sử / điều kiện bác bỏ |
|---|---|---|
| 01. Người phía sau | Yes | Không ghi dù hai hộp giao nhau |
| 02. Tay chạm, vật tĩnh | Yes | TOUCH |
| 03. Tay và vật cùng đi trong Z sau tiếp xúc | Yes | PICK_UP |
| 04. Người che 60%, vật còn nguyên | Yes | OCCLUDE |
| 05. Che kín lâu hơn τ, sau đó trống | Giữ Yes lúc che, No sau chuỗi trống đủ τ | OCCLUDE nếu xác định được, không tự thêm PICK_UP |
| 06. Mang sang bàn ngoài Z còn trong ảnh | No sau τ | PICK_UP khi thấy tiếp xúc và cùng đi |
| 07. Vật tự rơi ra đủ lâu | No | Không gán người |
| 08. Ra rồi về trước τ | Yes, không mở | Ghi tương tác thực tế |
| 09. Đang No, đúng vật về | Yes, đóng một lần | Ghi tương tác nếu thấy |
| 10. Vật tương tự sau gián đoạn | Giữ Yes hoặc No trước đó | Không tự nhận thay thế hoặc suy diễn người lấy |

Kiểm tra bổ sung với tâm 600 và 601 theo ví dụ §3, che đúng 50%, hai người che riêng 35% và 30%, hai vật dùng chung Z, mất hình sát τ, OUT đổi nguồn giữa chuỗi và camera lệch khi đã No. Ví dụ OUT từ giây 2 đến 4, mất hình ở 4,5, OUT từ 5 với τ = 3 thì mở sớm nhất tại 8 nếu có mẫu ở đó. Một người chỉ che tay lên vật khi vật vẫn hiện rõ có thể tạo TOUCH mà không tạo OCCLUDE.

## 5. Cách xác định công nghệ tốt nhất trên camera đích

1. **Kiểm tra logic trước.** Dùng nhãn bằng chứng chuẩn đưa vào hai nhánh, kiểm tra toàn bộ bảng và điều kiện biên. Sai logic thì sửa trước khi so checkpoint. Để tránh thiên lệch, chạy lại video theo từng tiền tố và so đầu ra tại cùng t với luồng online. Không dùng nội suy từ tương lai, chạy ngược video hoặc ghép lại ID sau khi đã xem hết clip.
2. **Đo B1 nguyên bản.** Gán nhãn theo §8, tách phiên huấn luyện, hiệu chỉnh và kiểm thử. Với một camera, ghi rõ giới hạn theo phiên. Đo kích thước tay, vật theo pixel và độ đồng thuận người gán nhãn. Quay thêm đoạn dài không sự kiện, tráo vật cùng mẫu và các clip giống nhau đến khi hết che. Cố định Z, τ theo nghiệp vụ. Hiệu chỉnh ngưỡng ID, vùng mù, thời lượng tiếp xúc, đồng chuyển động, dung sai đứng yên và gap trên validation.
3. **So từng thay đổi.** Dùng chung clip và cùng đầu vào của tầng đang so. Ưu tiên thay bằng nhãn chuẩn từng tầng trước để biết phần lỗi có thể giảm. Đo lại toàn hệ thống sau khi chọn vì lỗi các tầng có thể tương tác.

| Thứ tự | Giữ nguyên | So sánh | Chỉ số quyết định |
|---|---|---|---|
| 1 | Hộp và registry | DINOv2 đơn → thêm đối sánh cục bộ → IDOW. Thử WALDO riêng trên ảnh toàn cảnh | Nhận nhầm khi tráo, đóng nhầm tại cùng recall tìm lại |
| 2 | Ứng viên, thời gian | Chỉ vị trí cũ → quét Z → thêm kiểm tra vùng mù | Báo sai/giờ khi dịch trong Z, recall khi vật rời ảnh, thời lượng UNKNOWN |
| 3 | Prompt, mẫu ban đầu | SAM 2.1 → SAMURAI, thêm SAMVAS riêng cho hình toàn vật | Trôi ID, sai phía biên, sai q quanh 50%, nhầm người sau |
| 4 | Detection người | ByteTrack → BoT-SORT | Sai người tại thời điểm tương tác, phân mảnh đoạn |
| 5 | Crop nguồn và ID | 100DOH ↔ HOI-DETR, sau đó flow thưa ↔ RAFT | F1 từng nhãn, nhầm tay lướt, nhầm TOUCH với PICK_UP |
| 6 | Tập test và phần cứng | Ins-m ↔ Ins-s, Small ↔ Tiny, lịch gọi mô hình | Recall vật nhỏ, độ trễ p95, FPS, VRAM và frame rơi theo số cặp |

Ghép cảnh báo một-một theo vật và thời gian. Báo precision, recall, F1 sự kiện, báo sai/giờ camera, lặp, đóng đúng và hai độ trễ từ lúc rời thật và từ lúc quan sát được. Ghép lịch sử theo quỹ đạo người, vật, nhãn và tIoU. Báo precision, recall, F1 từng nhãn, tỷ lệ gán nhầm người phía sau. Quy tắc ghép phải cố định trước test. Tách dữ liệu chưa biết sự thật khỏi mẫu âm.

**Tiêu chí chốt.** Loại cấu hình vi phạm logic §3–6. Trong các cấu hình còn lại, xét báo sai/giờ tại cùng recall, tỷ lệ đóng nhầm, F1 từng tương tác và trễ theo tải. Khi chưa có trọng số chi phí và ngưỡng nghiệm thu, báo các phương án đánh đổi, không tự đặt điểm tổng hợp. Nếu chỉ được làm một thí nghiệm đầu tiên, dùng hai vật giống nhau và ba kết cục sau che gồm giữ nguyên, đổi chỗ trong Z và mang ra ngoài. Chạy thêm lượt thay bằng vật khác khi đang No để kiểm tra lỗi đóng nhầm.

## 6. Giới hạn và điểm cần kiểm chứng

B1 là thiết kế đề xuất. Chưa tải hoặc chạy các checkpoint cùng nhau, kiểm tra tương thích môi trường, giấy phép triển khai, hiệu năng GPU hay độ chính xác thực tế. Đặc biệt, HOI-DETR, SAM 2.1 và detector chạy đồng thời có thể vượt ngân sách. Không giảm tần suất đến mức bỏ qua tương tác ngắn mà chưa đo. Chưa có bằng chứng rằng một camera đủ phân biệt mọi cặp vật hay tiếp xúc bị che kín.

Áp dụng quy tắc tâm thuộc Z theo §3. Ưu tiên bảng chuyển trạng thái §4 và ca che kín §7 khi câu cuối phần tỷ lệ che ở §5 yêu cầu cập nhật No. Không sửa đặc tả gốc.

