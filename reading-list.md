# RODR-AE · Danh mục đọc theo kiến trúc B1

Đọc theo thứ tự **Full → Lite → Edge → nghiên cứu liên quan → benchmark**. Mỗi mục có thể đánh dấu khi đã giải thích được câu hỏi hoặc làm được phép kiểm tra đi kèm. Các số S trỏ tới đúng số nguồn trong [survey.md](survey.md). Tài liệu kỹ thuật và trang sản phẩm được phân biệt với bài báo.

- **A** · Đọc kỹ phương pháp, sơ đồ, ablation và ca lỗi trước khi triển khai phần tương ứng.
- **B** · Đọc chọn lọc hoặc tra cứu khi viết code và đánh giá.
- **C** · Hướng mở rộng. Chỉ đầu tư sau khi đo thấy lỗi tương ứng.
- Khi đọc mã, kiểm tra đầu vào, hệ tọa độ, đầu ra, bộ nhớ theo thời gian và phần nào cần huấn luyện. Không mặc định pipeline đánh giá offline dùng được cho luồng online.

## 1. B1-Full · Hiểu toàn bộ hệ thống

**Bắt đầu** bằng [problem.md §2–7](problem.md) và [baseline.md §1–4](baseline.md). Vẽ lại hai nhánh từ cùng một quan sát đến trạng thái vùng y và lịch sử H. Với Full, đi theo thứ tự dưới đây. Những kỹ thuật dùng chung chỉ liệt kê kỹ ở lần đầu.

### 1.1. Đăng ký, phát hiện và phân đoạn

- [ ] **F01 · A** [RTMDet — An Empirical Study of Designing Real-Time Object Detectors](https://arxiv.org/abs/2212.07784) và [cấu hình RTMDet-Ins](https://github.com/open-mmlab/mmdetection/tree/main/configs/rtmdet). Đọc backbone, neck đa tỉ lệ, head phân loại và hồi quy hộp, gán mẫu dương, nhánh mask động. So Ins-m với Ins-s ở cùng đầu vào 640. Kiểm tra mask nào thuộc người nào khi có nhiều detection.
- [ ] **F02 · A** Hình học hộp và mask theo [đặc tả §2–3](problem.md). Nắm crop ROI, resize, padding, phép đổi ngược về tọa độ camera, xyxy ↔ cxcywh, IoU, NMS, mask nhị phân. Phân biệt vùng quét kiêm vùng cho phép Z, hộp ban đầu B⁰ và mask toàn vật S. Tự giải thích vì sao tâm 600 và 601 cho kết quả khác nhau.
- [ ] **F03 · A** [SAM 2 — Segment Anything in Images and Videos](https://arxiv.org/abs/2408.00714) · S4 và [mã SAM 2.1](https://github.com/facebookresearch/sam2). Đọc Hiera Small, box prompt, memory encoder, memory attention, object pointer, mask decoder, dự đoán hiện diện. Xác định lúc nào được ghi bộ nhớ, ngừng ghi và khởi tạo lại. B1 chỉ truyền xuôi từ dữ liệu đã đến. SAM 2.1 là phiên bản checkpoint triển khai.

### 1.2. Theo dõi và xác minh đúng cá thể

- [ ] **F04 · A** [DINOv2 — Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193) · S8 và [mã tải ViT-S/14](https://github.com/facebookresearch/dinov2). Đọc self-distillation, CLS token, patch tokens. So embedding toàn crop với đặc trưng trong mask. Thực hành chuẩn hóa L2, cosine, ngưỡng tuyệt đối, khoảng cách top-1 với top-2 và mẫu âm cùng loại.
- [ ] **F05 · A** [ORB — An Efficient Alternative to SIFT or SURF](https://doi.org/10.1109/ICCV.2011.6126544). Đọc FAST, hướng điểm, BRIEF xoay, Hamming, ghép hai chiều và lọc cặp mơ hồ. Kiểm tra vật trơn, logo lặp và điểm thật ra nằm trên nền.
- [ ] **F06 · A** [Ví dụ ORB và RANSAC](https://scikit-image.org/docs/stable/auto_examples/transform/plot_fundamental_matrix.html). Học lấy mẫu giả thuyết, sai số chiếu, inlier, độ phủ điểm. Chọn similarity, affine hoặc homography theo hình học vật. Ví dụ minh họa cơ chế lọc, B1 không yêu cầu ước lượng ma trận cơ bản.
- [ ] **F07 · A** Bài toán gán tuyến tính, Hungarian và [API linear_sum_assignment](https://docs.scipy.org/doc/scipy-1.4.1/reference/generated/scipy.optimize.linear_sum_assignment.html). Lập ma trận chi phí ID × ứng viên, chặn cặp vô lý, thêm lựa chọn bỏ ghép. Thử hai vật cùng mẫu và chỉ một detection. Không ép gán cho cả hai hoặc tự đóng cảnh báo khi mơ hồ.
- [ ] **F08 · B** [SORT — Simple Online and Realtime Tracking](https://arxiv.org/abs/1602.00763). Đọc Kalman predict/update, mô hình vận tốc gần hằng, bất định và vòng đời track. Phân biệt hộp dự đoán giữa hai lượt detector với quan sát mới.
- [ ] **F09 · A** [ByteTrack](https://arxiv.org/abs/2110.06864) · S13. Đọc thuật toán hai lượt ghép detection điểm cao và thấp, lost track, tái kích hoạt và ID switch. Giữ ánh xạ track người ↔ detection ↔ mask ở cùng timestamp. Mã tạm không thay thế object_id trong registry.

### 1.3. Bằng chứng vùng và che khuất

- [ ] **F10 · A** [Detection of stationary foreground objects — A survey](https://www.sciencedirect.com/science/article/pii/S1077314216300972) · S10. Phân biệt foreground chuyển động, vật tĩnh mới, vật bị lấy, ghost, hấp thụ vào nền. So nền cố định, nền thích nghi, nền nhanh/chậm và phép trừ hai frame.
- [ ] **F11 · A** [Robust Detection of Abandoned and Removed Objects in Complex Surveillance Videos](https://rogerioferis.com/publications/SMCC-Abandoned.pdf) · S11. Tập trung vào phân tích vùng thay đổi, biên, bóng và phân biệt thêm/lấy. Tạo phản ví dụ vật rời vị trí cũ nhưng tâm vẫn trong Z.
- [ ] **F12 · A** [Quy tắc bằng chứng vùng B1 §3.2](baseline.md). Học căn chỉnh nền, bù sáng, độ mờ, sai khác ảnh, morphology, thành phần liên thông, tìm kiếm toàn Z có lề, vùng mù và chồng mask theo các tâm khả dĩ. Giải thích hai đường OUT và điều kiện từ chối. Đây là quy tắc tích hợp riêng cần kiểm nghiệm.
- [ ] **F13 · A** [Amodal Instance Segmentation with KINS](https://openaccess.thecvf.com/content_CVPR_2019/papers/Qi_Amodal_Instance_Segmentation_With_KINS_Dataset_CVPR_2019_paper.pdf) · S15. Phân biệt phần lộ, toàn hình nếu bỏ vật cản, hộp toàn vật và phần ẩn. Kiểm tra lỗi lệch tâm khi chỉ còn nửa vật.
- [ ] **F14 · A** [Instance-Wise Occlusion and Depth Orders in Natural Scenes](https://openaccess.thecvf.com/content/CVPR2022/papers/Lee_Instance-Wise_Occlusion_and_Depth_Orders_in_Natural_Scenes_CVPR_2022_paper.pdf) · S16. Học thứ tự che, thứ tự độ sâu và dấu hiệu tại biên. Tính q riêng từng người bằng phần người ở trước giao với S chia diện tích S. Kiểm thử 49%, 50%, 51% và hai người che 35% + 30%. KINS và InstaOrder cung cấp khái niệm và nhãn đối chứng, B1 chưa chọn hai mạng này làm thành phần chạy.

### 1.4. Tương tác người–tay–vật

- [ ] **F15 · A** [RTMPose](https://arxiv.org/abs/2303.07399). Đọc top-down pose, SimCC, confidence của khớp và đổi tọa độ từ crop người. Nối cổ tay, khuỷu và hướng cẳng tay với hộp tay. Chú ý trường hợp tay hai người giao nhau.
- [ ] **F16 · A** [Improving and Evaluating Hand-Object Interaction Detection](https://arxiv.org/abs/2606.17384) và [HOI-DETR, cấu hình và demo](https://github.com/AhmadDarKhalil/HOI-DETR). Đọc Co-DETR ở mức hiểu query và head liên kết, phân biệt tay → vật trực tiếp với vật thứ hai qua dụng cụ. Ghép vật dự đoán về đúng ID. Liên kết trực tiếp vẫn cần kiểm tra chuyển động để phân loại TOUCH hay PICK_UP.
- [ ] **F17 · A** [Lucas–Kanade và optical flow kim tự tháp](https://docs.opencv.org/3.4.9/db/d7f/tutorial_js_lucas_kanade.html). Đọc giả định độ sáng, điểm góc Shi–Tomasi, cửa sổ, pyramid, sai số thuận nghịch giữa hai frame đã có. Loại điểm tay và người khỏi tập điểm vật. Đo độ tin cậy khi ít điểm.
- [ ] **F18 · A** [Chuyển động và lịch sử B1 §3.4](baseline.md). Tính vận tốc theo timestamp, độ lệch điểm sau khử rung, cosine hướng, sai số tốc độ tương đối, vị trí tiếp xúc trong hệ vật và chuyển động quay. Phân biệt cùng hướng với cùng chuyển động. Khi thiếu điểm độc lập, không dùng vận tốc tay thay vật.
- [ ] **F19 · A** [FSM và đầu ra §4–7](problem.md). Nắm IN, OUT, UNKNOWN, Yes/No, thời gian liên tục τ, gap, mở/đóng đúng một lần, khóa đoạn theo vật–người–nhãn, đoạn chưa kết thúc. Viết tay đáp án cho 10 ca trước khi ghép model. Bổ sung OUT đổi nguồn, mất hình sát τ và OCCLUDE đồng thời TOUCH.

**Hoàn thành Full khi** bạn vẽ được đường đi từ ảnh đăng ký đến y và H, kể cả khi người che toàn bộ rồi rời đi, vật tự rơi hoặc vật tương tự xuất hiện trong lúc đang No.

## 2. B1-Lite · Những phần thay đổi trên GPU biên

Giữ F02, F04–F14 và F17–F19. Đọc lại F01 và F15 ở biến thể nhỏ. Lite thay SAM 2.1 và HOI-DETR, vẫn cần bằng chứng hình dạng và tiếp xúc.

- [ ] **L01 · A** [RTMDet-Ins-s](https://github.com/open-mmlab/mmdetection/tree/main/configs/rtmdet) và [RTMPose-s](https://arxiv.org/abs/2303.07399). So sánh recall vật nhỏ, chất lượng mask và sai số cổ tay ở cùng độ phân giải. Xem lỗi nào làm thay đổi kết quả phía sau.
- [ ] **L02 · A** [Mask Propagation Network for Video Object Segmentation](https://arxiv.org/abs/1810.10289). Đọc phần warp mask theo flow trong ROI. B1-Lite đề xuất truyền mask bằng flow rồi làm mới từ detector. Với flow thưa phải ước lượng phép biến đổi từ điểm hợp lệ hoặc nội suy trường dịch chuyển. Không bắt buộc đưa mạng của bài vào Lite.
- [ ] **L03 · A** [Understanding Human Hands in Contact at Internet Scale](https://arxiv.org/abs/2006.06669) · S18, [Hands23](https://fouheylab.eecs.umich.edu/~dandans/projects/hands23/) và [Detecting Human-Object Contact in Images](https://openaccess.thecvf.com/content/CVPR2023/papers/Chen_Detecting_Human-Object_Contact_in_Images_CVPR_2023_paper.pdf) · S19. So ba dạng supervision gồm trạng thái tay, cặp tay–vật và heatmap tiếp xúc. Chọn phần nhãn phù hợp cho crop tay–vật.
- [ ] **L04 · A** Thiết kế classifier nhẹ. Đọc cách tạo crop chứa cả vật, tay và ngữ cảnh, mã hóa vị trí từng đối tượng, binary cross-entropy, cân bằng lớp, hard-negative mining, precision–recall và hiệu chỉnh ngưỡng. Mẫu âm bắt buộc gồm chạm bàn, tay lướt qua và chạm vật bên cạnh. B1 chưa chốt backbone Lite cho phần này.
- [ ] **L05 · A** [Adaptive inference §1.2–1.4](baseline.md). Học Idle/Active/Recovery, keyframe, kích hoạt theo thay đổi, tái xác minh định kỳ bằng DINOv2, batch crop và giới hạn hàng đợi. Phân biệt bỏ một lần suy luận với quan sát UNKNOWN. Đo tỷ lệ bỏ sót chạm ngắn khi hạ tần suất.
- [ ] **L06 · C** [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531). Thử dùng Full làm teacher cho classifier nhỏ. Chỉ truyền tín hiệu sau khi đã ánh xạ về đúng cặp trên cùng crop. Dùng nhãn thật độc lập để kiểm tra lỗi teacher.

**Hoàn thành Lite khi** bạn chỉ ra được lúc nào mask được làm mới, lúc nào cần gọi DINOv2, và cách xác minh chạm dù đã bỏ HOI-DETR.

## 3. B1-Edge · Những phần thay đổi trên NPU trong camera

Giữ quy tắc hình học, định danh, ByteTrack, phân tích nền, flow, hai đầu ra và lịch điều phối. Edge bỏ pose toàn thân và thay DINOv2 bằng đối sánh nhẹ. Các model ghi “ứng viên” dưới đây dùng để học cách thiết kế, chưa chốt checkpoint.

- [ ] **E01 · A** [Searching for MobileNetV3](https://arxiv.org/abs/1905.02244). Đọc depthwise separable convolution, inverted residual, linear bottleneck, squeeze-and-excitation, hard-swish, Small và LR-ASPP. Tách hai nhiệm vụ gồm embedding nhận dạng cá thể và phân loại tiếp xúc trên cặp. Không giả định một checkpoint ImageNet giải được cả hai.
- [ ] **E02 · B** [YOLOX, biến thể Nano](https://arxiv.org/abs/2107.08430) · ứng viên detector. Đọc head anchor-free, tỉ lệ ảnh, NMS, recall người và vật nhỏ. So với RTMDet-Ins-s bằng cùng cảnh. Khi detector chỉ có hộp, phải bổ sung phân đoạn.
- [ ] **E03 · B** [Fast-SCNN](https://arxiv.org/abs/1902.04502) và LR-ASPP ở E01 · ứng viên phân đoạn. Phân biệt semantic và instance segmentation. Mask chung lớp người không đủ tính q theo từng người. Thử phân đoạn có điều kiện theo ROI của từng track và kiểm tra người chồng nhau.
- [ ] **E04 · A** [So sánh histogram bằng OpenCV](https://docs.opencv.org/5.0/tutorials/imgproc/histograms/histogram_comparison/histogram_comparison.html) + F05–F07. Học histogram màu có mask, chuẩn hóa, Bhattacharyya và histogram intersection. Hiệu chỉnh cách kết hợp ORB, màu và embedding khi một nhánh mất tín hiệu. Màu không đủ để đóng cảnh báo.
- [ ] **E05 · B** [MediaPipe Hands](https://arxiv.org/abs/2006.10214) · tham khảo nhánh phát hiện lòng bàn tay trên thiết bị. Đánh giá tay nhỏ và khuất. Khi không có skeleton, thử gắn tay theo mask người và quỹ đạo, từ chối nếu mơ hồ. Không bắt buộc chạy cả mạng landmark.
- [ ] **E06 · A** ROI frame differencing, ngưỡng nhiễu, cập nhật định kỳ, quét toàn ảnh và phục hồi. Mô phỏng người lấy vật rồi cảnh đứng yên. So hai frame liên tiếp có thể cho sai khác bằng 0, do đó vẫn cần ảnh đăng ký và bước xác minh trên toàn Z.
- [ ] **E07 · A** [Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference](https://arxiv.org/abs/1712.05877). Học scale, zero point, rounding, clipping, lượng tử hóa trọng số và activation. Phân biệt PTQ và QAT. Kiểm tra sau INT8 bằng ca sai ID, q sát 0,5 và chạm ngắn.
- [ ] **E08 · A** [Ngân sách §1.3](baseline.md). Học MACs, FLOPs, GOPS/TOPS, dung lượng trọng số, activation và workspace đỉnh, buffer camera, số crop, truyền CPU–NPU, CPU fallback, nhiệt và p95. Sau khi biết SoC mới chọn SDK, compiler, danh sách toán tử và công cụ profiling. Mục tiêu 6–11 triệu tham số chưa phải số đo.

**Hoàn thành Edge khi** bạn giải thích được cách chạy đủ hai nhánh lúc không có người, lúc hai người chồng nhau và lúc NPU quá tải, đồng thời xác định bằng chứng nào cần từ chối.

## 4. Nghiên cứu liên quan · Đọc theo câu hỏi của dự án

### 4.1. Hệ thống đầu cuối

| Mức | Bài hoặc tài liệu | Cần rút ra |
|---|---|---|
| A | [Security Event Recognition for Visual Surveillance](https://www.tnt.uni-hannover.de/papers/data/1230/isprs-annals-IV-1-W1-19-2017.pdf) · S26 | Đọc §2–3, Hình 6–8. Đăng ký vật nền, người gần nhất, di chuyển, tìm lại, tráo và mang đi. Viết lại logic khi chính chủ lấy vật vẫn phải báo |
| A | [Associating People Dropping off and Picking up Objects](https://dimadamen.github.io/DamenHoggBMVC07.pdf) · S27 | Ghép lượt đặt–lấy bằng nhiều giả thuyết. Xem lúc nào phải trì hoãn gán người và lỗi so màu quần áo |
| A | [Grab](https://arxiv.org/abs/2001.01033) · S30 | Tách người, tay, món hàng và sự kiện. Chỉ ra bằng chứng bị mất khi bỏ cân và RFID |
| B | [Intelligent Detection of Missing and Unattended Objects](https://ntut.elsevierpure.com/en/publications/intelligent-detection-of-missing-and-unattended-objects-in-comple/) · S28 | Phân loại bằng trọng tâm vùng thay đổi. Giải thích vì sao tâm này có thể khác tâm vật |
| B | [Deep Learning Based Missing Object Detection and Person Identification](https://doi.org/10.17993/3ctecno.2022.v11n2e42.51-57) · S29 | Đối chiếu so ảnh, phát hiện người và bằng chứng ghép đúng người |
| B | [intuVision Object Taken](https://intuvisiontech.com/events/object-taken) · S31, mô tả sản phẩm | Xây ca kiểm thử hộp đen về khoanh vùng, che tạm, lấy và đặt lại. Tách tuyên bố của hãng khỏi kết quả kiểm thử độc lập |
| C | [Fine-grained temporal–spatial cues for theft recognition](https://www.nature.com/articles/s41598-025-27031-8) · S32 | Đối chiếu phân loại hành vi trộm ở mức video với hai đầu ra theo từng vật |

Đọc lại F10–F11 cùng nhóm này. Khi so với hệ thống có sẵn, lập bảng các cột người chọn vật, ID vật lý, ra khỏi Z, mất quan sát, đủ τ, phục hồi, từng nhãn và lịch sử đúng người.

### 4.2. Phương án thay thế theo lỗi đo được

| Lỗi cần xử lý | Bài đọc | Ý tưởng cần thử |
|---|---|---|
| Thiếu lớp hoặc bỏ sót lúc đăng ký | B · [RT-DETR](https://arxiv.org/abs/2304.08069) S1, [Grounding DINO](https://arxiv.org/abs/2303.05499) S2, [SAM 3](https://arxiv.org/abs/2511.16719) S3 | Tách phát hiện theo lớp, prompt văn bản và khái niệm theo ảnh mẫu. Chấm recall đăng ký riêng với xác minh cá thể |
| Trôi mask và mất dấu dài | B · [SAMURAI](https://arxiv.org/abs/2411.11922) S5, [Siam R-CNN](https://openaccess.thecvf.com/content_CVPR_2020/papers/Voigtlaender_Siam_R-CNN_Visual_Tracking_by_Re-Detection_CVPR_2020_paper.pdf) S6 | Chọn bộ nhớ theo chuyển động, phát hiện lại toàn cảnh. Đo hồi phục sau che |
| Tracker tự củng cố dự đoán sai | C · [When Trackers Fail](https://arxiv.org/abs/2610.15929) S7 | Xác minh độc lập, phục hồi và chi phí VLM. Kiểm tra có dùng frame tương lai |
| Đóng nhầm khi tráo đồ | A · [IDOW](https://arxiv.org/abs/2503.00359), [WALDO](https://arxiv.org/abs/2608.28216), B · [DELG](https://arxiv.org/abs/2001.05027) S9 | Học đối sánh với mẫu gây nhầm, phát hiện từ một ảnh, tùy chọn vắng mặt, ghép đặc trưng toàn cục và cục bộ. Đo trên hộp chuẩn và hộp detector |
| Đổi ID người khi trao đồ | B · [Deep SORT](https://arxiv.org/abs/1703.07402), [BoT-SORT](https://arxiv.org/abs/2206.14651) S14 | Học khoảng cách ngoại hình, kết hợp chuyển động, bù camera. Giữ detection cố định |
| Sai hình toàn vật hoặc sai phía trước | B · [SAMVAS](https://arxiv.org/abs/2612.04970), C · [Depth Anything V2](https://arxiv.org/abs/2406.09414) S17 | Tách lỗi hình toàn vật và lỗi thứ tự trước–sau. Depth chỉ là tín hiệu phụ |
| Khó thấy tiếp xúc từ một góc | C · [SHOW3D](https://openaccess.thecvf.com/content/CVPR2026/papers/Rim_SHOW3D_Capturing_Scenes_of_3D_Hands_and_Objects_in_the_CVPR_2026_paper.pdf) S20 | Xem hình học tay–vật 3D có thể cung cấp nhãn nào cho dữ liệu RGB |
| Flow thưa thiếu điểm | B · [RAFT](https://arxiv.org/abs/2003.12039) S21 | So flow dày và thưa trên cùng crop. Kiểm tra flow tay lẫn vào vật |
| Nhầm các pha chạm, cầm và di chuyển | B · [ST-HOI](https://arxiv.org/abs/2105.11731) S22, C · [LSTR](https://arxiv.org/abs/2107.03377) S23 | Quan hệ không–thời gian, bộ nhớ ngắn/dài, kiểm tra tính nhân quả. Giữ FSM quyết định cảnh báo |

Các bài dẫn qua arXiv là phiên bản tham khảo. Khi đưa vào báo cáo học thuật, kiểm tra phiên bản xuất bản, protocol và dữ liệu đầu vào của từng kết quả. S25 là [PRISMA-ScR](https://www.prisma-statement.org/scoping), chỉ cần khi viết phương pháp khảo sát.

## 5. Đọc benchmark và đánh giá sau khi nắm kiến trúc

- [ ] **A** [HOTA](https://arxiv.org/abs/2009.07736) · S24. Phân biệt DetA, AssA, HOTA, IDF1 và ID switch. Một ID switch đúng lúc trao vật có thể làm sai cả lịch sử.
- [ ] **B** [CDnet 2014](https://changedetection.net/dataset2014/) · S12. Xem quy ước mask, ROI, frame và vùng bỏ qua. Điểm foreground không đo trực tiếp cảnh báo rời vùng.
- [ ] **A** [Kế hoạch dữ liệu và quy tắc chấm](datasets.md) cùng [ma trận 27 dataset](dataset_matrix.csv). Ôn box/mask AP, J&F, recall sau che, nhận nhầm tại cùng recall, MAE q, tIoU, ghép đoạn một-một, F1 từng nhãn, báo sai/giờ, trễ theo hai mốc, đóng nhầm và tỷ lệ UNKNOWN. Dataset có nhãn gần giống vẫn cần ánh xạ theo §5 của đặc tả.

Tra cứu nhãn của từng nhóm theo bảng sau. Đường dẫn từng dataset và các trường cần gán bổ sung nằm trong hai tệp trên.

| Câu hỏi | Dataset cần tra |
|---|---|
| Cảnh nào gần quy trình nghiệp vụ? | SERD, MEVA KF1, RetailAction, ASODds, CAVIAR – LeftBag, PETS 2007, ABODA, VIRAT Ground |
| Đúng lớp, đúng cá thể, còn hay mất? | COCO 2017 val, InsDet, OxUvA, LVOS v2, CDnet 2014 |
| Gắn đúng người và khớp tay? | MOT17, PoseTrack21 |
| Nhìn thấy bao nhiêu, ai ở phía trước? | InstaOrder, OVIS, MOVi-MC-AC, KINS, Real-VAS |
| Có thực sự chạm và cùng chuyển động? | 100DOH, Hands23, EPIC-KITCHENS VISOR, ChildPlay-Hand, Action Genome, DexYCB, TAP-Vid DAVIS |

## 6. Cách dùng danh mục khi triển khai

| Mốc | Bài tập tự kiểm tra |
|---|---|
| Sau Full | Vẽ hai timeline y và H cho cùng một video. Xác định đâu là bằng chứng trực tiếp, dự đoán và chưa rõ |
| Sau Lite | Đánh dấu module bị thay, module chạy thưa và tín hiệu kích hoạt lại. Chọn một clip TOUCH ngắn kiểm tra rủi ro bỏ sót |
| Sau Edge | Lập bảng từng mạng, kích thước input, số lượt/s, số crop, RAM đỉnh, toán tử NPU và đường CPU fallback |
| Sau các bài liên quan | Lập một giả thuyết cải tiến cho mỗi lỗi đã đo. Giữ các đầu vào khác cố định, chọn metric trước khi chạy |

Với mỗi paper, ghi lại sáu ý gồm câu hỏi, đầu vào và nhãn, thuật toán, dữ liệu có thể dùng tại t, ca thất bại và phép thử trên B1. Nếu phần nào chưa được tác giả đánh giá, giữ thành câu hỏi mở.
