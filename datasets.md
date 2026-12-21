# RODR-AE · Dữ liệu đánh giá B1 và kế hoạch tự xây dựng

17/12/2026 · [Đặc tả](problem.md) · [Kiến trúc B1](baseline.md) · [Bảng CSV](dataset_matrix.csv)

## Kết luận để chọn dữ liệu

**Nên tự quay bộ kiểm thử cuối ngay từ vòng đầu.** Trong 27 bộ được đối chiếu, chưa xác minh được bộ nào cho phép chấm đồng thời trạng thái từng vật, vòng đời cảnh báo và ba nhãn đúng cặp người–vật theo §3–8 bằng nhãn có sẵn. Dữ liệu công khai vẫn giúp tìm tầng gây lỗi trước khi đầu tư gán nhãn diện rộng.

- **Ưu tiên cho nhánh vùng** dùng InsDet kiểm tra nhận nhầm, OxUvA kiểm tra phục hồi, CDnet kiểm tra phản ứng với nền. Tìm nguồn SERD và ASODds song song, không để việc xin dữ liệu chặn đợt quay. SERD sát tình huống nhưng chưa rõ chi tiết nhãn.
- **Ưu tiên cho nhánh lịch sử** dùng RetailAction cho thời điểm và vị trí tương tác từ camera trần, ChildPlay-Hand cho đúng tay–người–vật, Hands23 cho liên kết trực tiếp và InstaOrder cho trước–sau. Không ép các nhãn này thành ba nhãn đích.
- **Ưu tiên cho tích hợp** lấy mẫu từ MEVA và RetailAction để kiểm tra luồng xử lý trước. Tự quay các ca có vật đăng ký, tráo vật, trả về và che nhiều người. Không cần tải hết 27 bộ. Điểm cao cho một tác vụ hẹp không kéo theo ưu tiên tải cao.
- **Ưu tiên cho máy trạng thái** tạo chuỗi timestamp và bằng chứng có đáp án độc lập. Mọi bộ video đều thiếu ít nhất một điều kiện để kiểm tra trọn bảng chuyển trạng thái.

## Cách đọc phần trăm

Điểm là **ước lượng mức tương thích thiết kế**, không phải accuracy, tỷ lệ video dùng được, tỷ lệ chi phí tiết kiệm hay xác suất thành công. Chấm trên phần dữ liệu liên quan trước khi nhóm gán thêm nhãn. Hai cột độc lập, không cộng điểm giữa các bộ.

| Điểm | Năm tiêu chí theo thứ tự trong mã |
|---|---|
| M · module | M1 tương đồng cảnh quay với CCTV, M2 khớp nhãn với tác vụ ghi trên dòng, M3 phù hợp đơn vị đánh giá như pixel, cặp hoặc đoạn, M4 tình huống khó hoặc mẫu âm, M5 khả năng dùng nhãn để tính metric của tác vụ đó |
| B · toàn B1 | B1 cảnh liên tục từ camera cố định, B2 vật cụ thể và khả năng theo ID từ lúc chọn, B3 bằng chứng vùng gồm quan sát được, rời, trở lại và thời gian, B4 người và quỹ đạo gắn tương tác, B5 bằng chứng theo cặp cho TOUCH, PICK_UP, OCCLUDE |

Mỗi tiêu chí nhận 0 khi chưa có bằng chứng hữu dụng, 1 khi chỉ có tín hiệu gián tiếp, 2 khi dùng được một phần cần bổ sung nhiều, 3 khi gần đủ và cần đối chiếu, 4 khi dùng trực tiếp cho tiêu chí tương ứng ở tập con đã chọn. Mỗi điểm thô tương ứng 5 điểm phần trăm. Cột mã trong CSV được tách thành 10 trường. Điểm B4 tối đa cho quỹ đạo người có ID như MOT17, còn việc liên kết với vật được xét ở B5. B3 không cho điểm chỉ vì có thể tự vẽ Z.

Ví dụ RetailAction có M = 5 × (4 + 3 + 4 + 3 + 4) = 90% cho định vị tương tác gốc. B = 5 × (4 + 1 + 1 + 2 + 3) = 55%. Camera phù hợp, có thời điểm và điểm tương tác, nhưng ít căn cứ để theo đúng vật sau khi trả về. Nếu đòi cả ba nhãn và vòng đời cảnh báo, bộ này vẫn chưa đủ điều kiện nghiệm thu. Điểm có bước 5%, chênh 5–10 điểm nên coi là gần nhau cho đến khi kiểm tra mẫu. Điểm cao của hai dòng khác tác vụ không cho biết mô hình nào tốt hơn.

**Giới hạn nguồn.** Khảo sát chọn lọc theo tài liệu công khai, chưa tải video, chạy loader, đếm nhãn hay xác nhận giấy phép từng phiên bản. “Thiếu” bao gồm cả trường chưa xác minh được khi tài liệu không đủ, đã ghi rõ các trường hợp quan trọng. Mức sẵn có thực tế cần kiểm tra riêng. Các đường dẫn trong bảng là trang dữ liệu, kho mã, bài công bố hoặc tài liệu mô tả. Không phải mọi liên kết đều là link tải. Mỗi dataset được chấm một lần cho mục đích chính, các ứng dụng phụ bên dưới cần kiểm tra theo metric tương ứng.

## Bản đồ 27 dataset

### A. Cảnh giám sát và tương tác đầu cuối

| Dataset và tác vụ chính | M | B | Dữ liệu sẵn có | Thiếu hoặc khác §1–8 | Hướng xử lý |
|---|---:|---:|---|---|---|
| [SERD](https://www.tnt.uni-hannover.de/en/project/surveillance/?publ=2) · Chuỗi di chuyển, tráo và lấy đồ | 70% | 45% | Camera giám sát, kịch bản để đồ, chuyển vị trí, đổi túi và mang khỏi phòng. Tác giả công bố có gán nhãn thủ công [S1]. | Chưa xác minh schema ID, box, mật độ nhãn hay quyền tải. Nhãn chủ hoặc trộm không biểu diễn hai đầu ra B1. | Liên hệ nhóm tác giả nếu cần. Kiểm tra file nhãn trước khi đưa vào lịch. Nếu thiếu, quay lại kịch bản Hình 6–8 và đánh dấu danh tính vật, Z, che, trả về. |
| [MEVA KF1](https://mevadata.org/) · Sự kiện người lấy/đặt trong CCTV | 85% | 60% | Video nhiều camera, hoạt động dàn dựng và tự nhiên. Từ điển ActEV có person_picks_up_object và person_puts_down_object [S2]. | Không mặc định mọi giờ đều được gán nhãn hoặc mọi vật cầm đều có track độc lập. Chưa có kiểm chứng tiếp xúc, q, trạng thái Z. | Lọc activity có trong bản release, nối actor với geometry theo thời gian. Lấy một góc, thêm track vật cả trước và sau, kiểm tra tay và đoạn không hành động. |
| [RetailAction](https://huggingface.co/datasets/standard-cognition/RetailAction) · Định vị TOUCH và lấy hàng theo thời gian | 90% | 55% | Camera trần cửa hàng đồng bộ, đoạn Take, Put, Touch và điểm tương tác. Có dữ liệu pose ước lượng [S3]. | Điểm tương tác không phải hộp vật. Không có bảo đảm ID vật xuyên lượt trả, q hay vật đứng yên. Tập đã lọc đoạn âm. | Chọn một view cố định. Gán ID, hộp vật và chuyển động. Kiểm tra tiếp xúc thấy được trong view này. Dùng cho F1 đoạn đã xác minh, không tính báo sai/giờ. |
| [ASODds](https://arantxa.ii.uam.es/~jms/pfcsteleco/lecturas/20110714LuisCaro.pdf#page=88) · Phân biệt vật mới và bị lấy khỏi nền | 70% | 30% | Tài liệu mô tả mẫu nền, vùng thay đổi, mask và sự kiện abandoned/stolen có vị trí. Có nhánh mask thủ công và kết quả trích xuất. | Đơn vị thống kê có thể là blob lặp, không phải từng lần lấy. Chưa xác nhận link tải gốc và video liên tục. Thiếu quan hệ tay, ID phục hồi. | Dùng mask thủ công cho chuẩn, tách theo video gốc. Đo phân loại thay đổi cục bộ, không tạo τ từ cặp ảnh. Nếu thiếu file dùng video tự quay có ảnh trước/sau. |
| [CAVIAR – LeftBag](https://homepages.inf.ed.ac.uk/rbf/CAVIAR/gt.htm) · Theo dõi người và túi ở cảnh tĩnh | 75% | 50% | Các clip bỏ túi ở tường, sau ghế, XML ground truth. Có thể xem chi tiết từng kịch bản [S4]. | Độ phân giải thấp. Để túi lại chưa phải lấy đi. Không giả định XML có đầy đủ track túi và nhãn tiếp xúc. | Duyệt XML và frame rõ sau khi đặt. Tạo registry ở đó. Gán che và xác nhận còn trong vùng, dùng làm ca không được báo dù chủ đi xa. |
| [PETS 2007](https://www.mdpi.com/1424-8220/18/12/4290) · Lấy hành lý, người đi ngang, che | 70% | 45% | Cảnh ga, nhiều góc, có tình huống vật bị lấy theo Bảng 4 [S4]. Liao dùng camera 3 [S1]. | Chưa kiểm chứng gói tải và nhãn ID túi đầy đủ. Không có căn cứ dùng nhãn chủ làm người tiếp xúc. | Chọn một góc, gán lại đoạn theo từng túi và người. Góc khác chỉ dùng đối soát. Kiểm tra trùng nguồn ASODds. |
| [ABODA – bản bổ sung sự kiện](https://github.com/maxnaro/ABODA) · Báo sai khi vật vẫn ở đó | 70% | 35% | 11 chuỗi về đồ bỏ lại. Bản fork mô tả mốc bỏ lại và ROI túi khi có. | Không phải nhãn rời Z, ROI không liên tục, một số trường có thể rỗng. Thiếu tay, người và trả đúng vật. | Kiểm tra từng bản ghi. Đăng ký sau mốc bỏ khi túi rõ, duyệt toàn đoạn còn túi để tạo mẫu âm. Tách giờ không xác minh được. |
| [VIRAT Ground](https://viratdata.org/) · Bám người mang vật ngoài trời | 70% | 45% | Camera giám sát, hoạt động như người mang vật, tương tác xe. Có các phiên bản và điều kiện truy cập khác nhau. | Carry không chứng minh có quan sát thời điểm chạm rồi cùng đi. Vật nhỏ, thiếu hình toàn vật và q theo người. | Chọn clip đủ pixel, kiểm tra bản nhãn, gán track vật và thời điểm bắt đầu tiếp xúc nếu thấy. Chỉ có đoạn mang thì đo duy trì bám. |

### B. Phát hiện, xác minh, tracking, nền và pose

| Dataset và tác vụ chính | M | B | Dữ liệu sẵn có | Thiếu hoặc khác §1–8 | Hướng xử lý |
|---|---:|---:|---|---|---|
| [COCO 2017 val](https://cocodataset.org/) · RTMDet-Ins và khớp người tĩnh | 80% | 10% | Ảnh, lớp, hộp và mask instance, tập keypoints người. Hữu ích kiểm tra đầu ra mô hình và biến đổi tọa độ. | Không video, không ID xuyên frame, không động tác hoặc che theo cặp. Có thể cùng miền huấn luyện checkpoint. | Đo box/mask AP, recall theo cỡ vật và lỗi cổ tay trên nhãn hợp lệ. Chốt thêm danh sách vật thực tế bị thiếu lớp. |
| [InsDet – Multi-view Instance Capture](https://github.com/insdet/instance-detection) · DINOv2, ORB và tìm đúng cá thể | 90% | 10% | 100 vật với 24 góc mẫu, 160 ảnh cảnh thử có hộp, 200 ảnh nền. Có mask ảnh mẫu. | Không quỹ đạo, không giai đoạn mất dấu và quay lại. Dùng cả 24 mẫu làm bài dễ hơn đăng ký một lần. | Chỉ lấy một mẫu mỗi ID. Tạo cặp đúng, sai cùng loại nếu có, nền trống và cảnh không chứa đích sau kiểm nhãn. Đo FAR tại cùng recall. |
| [OxUvA](https://oxuva.github.io/long-term-tracking-benchmark/) · Mất dấu và tái xuất hiện | 85% | 30% | Video dài, mục tiêu khởi tạo, đánh giá hộp và có mặt/vắng mặt ở các mốc thưa. | Vắng mặt trong ảnh không phân biệt che và ra khỏi Z. Không nhãn người liên quan. Không thể kiểm tra mọi thời điểm τ. | Dùng dev có nhãn, chấm đúng các mốc, đo tìm lại và báo có nhầm. Không nội suy xuyên khoảng biến mất. |
| [LVOS v2](https://github.com/LingyiHongfd/LVOS) · SAM 2.1 bám mask dài hạn | 85% | 25% | Video dài có ID mục tiêu và mask theo các frame gán nhãn. Có tình huống biến mất, tái xuất hiện [S5]. | Mask nhìn thấy không cho hộp toàn vật khi che. Test công khai có giới hạn nhãn. Thiếu liên kết tay và Z. | Dùng val đúng phiên bản, lấy hộp đầu làm prompt, chỉ chạy xuôi. Đo J&F, lỗi đổi vật sau che. Không đưa mask tương lai vào tracker. |
| [CDnet 2014](https://changedetection.net/dataset2014/) · Sai khác nền và vật tạm dừng | 90% | 25% | Mask tiền cảnh theo pixel, ROI và các nhóm Intermittent Object Motion, Shadow, Camera Jitter. | Foreground không định danh vật. Không có nhãn đúng vật đã ra ngoài, TOUCH hoặc người che. | Chấm mask trên pixel và khoảng hợp lệ, tách bóng, bỏ vùng không xác định. Dùng camera rung kiểm tra phát hiện mất căn chỉnh, không coi mọi pixel thay đổi là OUT. |
| [MOT17](https://arxiv.org/abs/2010.07548) · ByteTrack và đổi ID người | 90% | 30% | Video người đi bộ, hộp, ID và thông tin visibility. Có cảnh tĩnh và di động. | Không liên kết người–đồ vật, không điểm tay. Visibility người không phải tỷ lệ vật bị người đó che. | Chọn chuỗi camera tĩnh trong train có GT. Chạy cùng detection cho hai tracker, mỗi video tính một lần dù có nhiều bộ detection. Đo HOTA, AssA, ID switch. |
| [PoseTrack21](https://github.com/anDoer/PoseTrack21/blob/main/doc/dataset_structure.md) · RTMPose và nối skeleton–track | 90% | 30% | Box người, ID và khớp cơ thể trên frame được đánh dấu có nhãn. | Không có cặp tay–vật và mask tiếp xúc. Khớp cổ tay không biểu diễn đầu ngón. | Chấm cổ tay và khuỷu, tỷ lệ nối nhầm người khi tay giao nhau trên tập con duyệt. Tôn trọng cờ frame có nhãn. |

### C. Che khuất, tay và chuyển động

| Dataset và tác vụ chính | M | B | Dữ liệu sẵn có | Thiếu hoặc khác §1–8 | Hướng xử lý |
|---|---:|---:|---|---|---|
| [InstaOrder](https://github.com/POSTECH-CVLab/InstaOrder) · Thứ tự che trước–sau | 80% | 15% | Mask instance liên kết COCO, nhãn cặp che và thứ tự độ sâu. | Ảnh đơn, không nhãn q theo thời gian, mask nhìn thấy chưa đủ làm mẫu số toàn vật. | Lọc cặp người–vật, đánh giá hướng che, ưu tiên người phía sau. Không chấm diện tích toàn vật bằng mask nhìn thấy. |
| [OVIS](https://arxiv.org/abs/2102.01558) · Bám vật khi che nặng | 85% | 30% | Video instance segmentation thiết kế cho nhiều mức che, mask và track đối tượng. | Không mặc định có mask amodal, ID tác nhân gây che hoặc q theo người. Không nhãn lấy và chạm. | Đo mất bám và phục hồi theo mức che trên split có nhãn. Chọn đoạn vật tĩnh rõ trước che rồi bổ sung toàn hình và người che. |
| [MOVi-MC-AC](https://arxiv.org/abs/2507.00339) · Ước lượng mask toàn vật | 80% | 25% | Video tổng hợp nhiều góc, vật gia dụng mô phỏng, nhãn amodal [S6]. | Miền tổng hợp, không bảo đảm người thật và tay che. Không có q theo người CCTV. | Cố định một view. Đo IoU toàn hình. Nếu có mask hiện và toàn hình đồng bộ, tính phần bị che tổng cộng. Không quy hết cho một người. |
| [100DOH](https://arxiv.org/abs/2006.06669) · Phát hiện tiếp xúc tay–vật | 80% | 15% | 100 nghìn frame gán nhãn tay, bên tay, trạng thái tiếp xúc, hộp vật tiếp xúc. | Không đảm bảo chuỗi ID người và vật liên tục, không có tiêu chí đứng yên của TOUCH. | Đo đúng cặp tay–vật cùng trạng thái tiếp xúc, phân tầng kích thước tay. Không coi trạng thái tiếp xúc vật có thể mang là PICK_UP. |
| [EPIC-KITCHENS VISOR](https://epic-kitchens.github.io/VISOR/) · Mask tay, vật đang thao tác và tiếp xúc | 75% | 30% | Video góc người đeo, mask tay và vật hoạt động, quan hệ tiếp xúc, có cả nhãn thủ công và mask nội suy. | Tay lớn, khác camera xa. Không có đủ hộp toàn người. Nhãn nội suy không độc lập với thuật toán. | Chấm nhãn tay thủ công, tách mask nội suy. Đo sai số loại pixel tay khỏi flow vật, không chấm ID người. |
| [ChildPlay-Hand](https://github.com/idiap/childplay_hand) · Ghép đúng người–tay–vật và pha thao tác | 90% | 55% | Video góc thứ ba, hộp người và vật, thao tác từng tay gồm grasp, hold, operate, release [S7]. | Không mặc định ID vật bền qua nhiều lượt, không nhãn đứng yên, q và vùng. Hold có thể chỉ giữ vật tĩnh. | Dùng giai đoạn grasp để tìm ứng viên, gán thêm chuyển động vật và kiểm tra đúng người. Tách đoạn đã cầm trước khi clip bắt đầu. |
| [Action Genome](https://github.com/JingweiJ/ActionGenome) · Quan hệ người–vật trên frame | 70% | 40% | Các frame chọn từ video hành động, hộp người, hộp vật, cờ nhìn thấy và quan hệ như touching, holding. | Nhãn thưa, quan hệ có thể đồng thời. Không có bằng chứng đầy đủ về tay, chuyển động hay τ. | Dùng để kiểm tra xếp hạng cặp và lỗi nhầm holding với touching. Bổ sung đoạn liên tục trước khi chấm F1 sự kiện. |
| [DexYCB](https://dex-ycb.github.io/assets/chao_cvpr2021.pdf) · Đo đồng chuyển động và xoay vật | 90% | 50% | Nhiều camera quan sát thao tác cầm vật, pose tay và pose 6D của vật, mô hình vật, hiệu chuẩn. | Cảnh phòng thí nghiệm, thiếu nhiều người cạnh tranh, pose gần nhau không chứng minh tiếp xúc và không có lịch sử B1. | Chọn một RGB, chiếu điểm 3D vật và tay sang 2D làm tham chiếu, lọc theo visibility, duyệt đoạn tiếp xúc. Chiều sâu chỉ dùng tạo nhãn. |
| [TAP-Vid DAVIS](https://github.com/google-deepmind/tapnet/blob/main/tapnet/tapvid/README.md) · Lucas–Kanade và độ tin cậy của điểm bám | 85% | 15% | Điểm truy vấn, quỹ đạo 2D, cờ bị che của điểm theo thời gian. | Điểm không mặc định thuộc tay hoặc vật đã đăng ký. Không có nhãn đồng chuyển động của cặp. | Chọn điểm từ lần thấy đầu, chấm về sau, sai số điểm nhìn được và tỷ lệ tiếp tục bám nhầm khi che. Dùng DexYCB để kiểm tra cặp. |
| [Hands23](https://fouheylab.eecs.umich.edu/~dandans/projects/hands23/) · HOI-DETR và tiếp xúc trực tiếp | 85% | 20% | Hộp tay, vật thứ nhất và thứ hai, nhãn chạm, cầm, sử dụng, kiểu nắm. Có bản hiệu chỉnh của nhóm HOI-DETR [S8]. | Không có liên tục thời gian để kiểm chứng vật đứng yên. Vật thứ hai có thể chỉ được tác động qua dụng cụ. | Cố định phiên bản nhãn, chấm đúng liên kết tay–vật thứ nhất. Dùng tác động gián tiếp làm ca loại trừ. Không dùng lại train của checkpoint để nghiệm thu. |
| [KINS](https://openaccess.thecvf.com/content_CVPR_2019/papers/Qi_Amodal_Instance_Segmentation_With_KINS_Dataset_CVPR_2019_paper.pdf) · Mask nhìn thấy và toàn hình | 75% | 10% | Ảnh giao thông có phân đoạn phần thấy và toàn vật. Hỗ trợ kiểm tra sai số mẫu số khi bị che. | Khác vật dụng trong phòng. Không có đoạn che theo từng người hoặc tín hiệu tay. | Đo IoU amodal và sai số diện tích. Tỷ lệ phần khuất tổng cộng chỉ làm nhãn cho một người khi đã xác minh đúng một tác nhân. |
| [Real-VAS](https://arxiv.org/abs/2611.00430) · Khôi phục hình toàn vật qua che | 80% | 25% | Video ghép từ ảnh thực, tạo hình toàn vật và ranh giới che từ nguồn chưa che [S9]. | Che ghép không tương đương người thật nhấc vật. Chưa xác minh đủ file nhãn cho mọi cảnh hoặc ID người. | Đo truyền mask từ trước tới trong che. Học cách tạo bộ phụ bằng mask người hiện trường ghép lên vật rõ để kiểm tra q sát 50%. Giữ riêng với test thật. |

## Ánh xạ vào từng module của B1

| Module | Thử trước → đối chứng khi cần | Đầu ra cần chấm riêng trên dữ liệu đích |
|---|---|---|
| Đăng ký và RTMDet-Ins-m | COCO → video camera thật | Recall vật muốn đăng ký theo lớp và pixel, số đề xuất sai, độ lệch B⁰. Ghi cả vật người dùng muốn chọn nhưng detector không đề xuất. Chỉ vật được chọn mới tham gia giám sát |
| SAM 2.1 | LVOS v2 → OVIS | J&F phần nhìn thấy, lỗi tâm toàn vật làm đổi IN/OUT, trôi sang vật khác sau che. Tách hộp chuẩn ban đầu và hộp vận hành |
| Xác minh DINOv2, ORB, RANSAC | InsDet → OxUvA | FAR nhận sai cá thể tại cùng recall, thời gian phục hồi và số đóng nhầm khi thay vật. Chạy với hộp chuẩn rồi hộp mô hình |
| Nền và vắng mặt | CDnet → ASODds hoặc CAVIAR | Tách OUT do vật ở ngoài và OUT do xác nhận trống. Đo OUT giả khi chỉ đổi chỗ trong Z và khi còn vùng mù, tỷ lệ UNKNOWN và chuỗi UNKNOWN dài nhất |
| ByteTrack | MOT17 → MEVA | HOTA, AssA, ID switch và đổi ID đúng lúc tương tác. Nối track dự đoán với GT theo quỹ đạo trước khi chấm sự kiện |
| RTMPose-m | PoseTrack21 → ChildPlay-Hand | Sai số cổ tay theo cỡ người và tỷ lệ gán nhầm chủ tay trên đoạn hai người vươn tay |
| HOI-DETR | Hands23 → 100DOH, VISOR, RetailAction | Precision/recall đúng tay–vật trực tiếp. Đo riêng tay gần, chạm bàn và tác động qua dụng cụ |
| Thứ tự che và q | InstaOrder → KINS, Real-VAS hoặc MOVi-MC-AC | Sai hướng trước–sau, IoU toàn hình, MAE q theo từng người, F1 OCCLUDE quanh 0,5 và khi che kín |
| Lucas–Kanade và đồng chuyển động | TAP-Vid DAVIS → DexYCB | Sai số điểm nhìn thấy, chuyển động giả do tay, nhầm vật tự rơi, nhầm xoay với đứng yên, F1 PICK_UP khi đẩy trên bàn |
| Tổng hợp bằng chứng | Chuỗi chuẩn tự tạo → video tự quay với nhãn trung gian | So từng nguồn bằng chứng với GT. Chạy lại khi thay từng tầng bằng nhãn chuẩn để ước lượng mức giảm lỗi |
| Cảnh báo và lịch sử | MEVA, RetailAction, SERD nếu có → phiên đích liên tục | Hai bảng chỉ số độc lập theo §8. Không gộp thành một accuracy |

### Quy tắc chuyển nhãn trước khi đo

1. **Giữ nguyên** ID, box, mask, keypoint, timestamp và nhãn gốc cùng phiên bản. Quy đổi tọa độ về ảnh gốc, hộp dạng tâm, thời gian theo PTS của video. Đánh dấu frame chưa gán nhãn, tách khỏi âm tính. Với dataset không có PTS, chỉ quy đổi bằng chỉ số frame khi đã xác minh tốc độ khung cố định.
2. **Ghi lại Z** do người vận hành khoanh ban đầu. Nếu bộ dữ liệu thiếu Z, người đánh giá khoanh vùng trên ảnh đăng ký trước khi xem diễn biến và dùng cùng vùng cho mọi cấu hình. Khi chắc đúng ID, có hộp toàn vật, mới suy IN/OUT từ tâm. Tâm trên biên thuộc IN. Không lấy tâm phần nhìn thấy. Không suy OUT từ absent, ID mất, nền đổi hoặc không thấy vật trong khung.
3. **Cần người kiểm tra** Take, PickUp và Grasp chỉ gợi ý mốc. Phải có tiếp xúc rồi cùng chuyển động của đúng cặp. Touch trong retail còn phải kiểm tra vật đứng yên. Put không tự đóng cảnh báo. Kiểm tra cùng vật và tâm trong Z. Các clip chỉ có nhãn gốc được báo kết quả theo tác vụ gốc.
4. **Cần gán mới** S toàn vật và phần người nằm trước vật. Chỉ tính q cho từng người trên phần có bằng chứng về thứ tự. Không cộng che của hai người thành nhãn cho một người. Ví dụ 350 và 300 pixel rời nhau trên 1.000 pixel làm khuất tổng cộng 65%, không ai vượt 50%. Nếu không định vị được, giữ trạng thái trước và hủy chuỗi chờ theo quy ước đã thống nhất.
5. **Cần tách tài liệu thật khỏi dự đoán.** Pose ước lượng, mask do SAM sinh hoặc mask nội suy chỉ dùng khởi tạo gán nhãn khi được phép. Người gán phải sửa độc lập, nhất là khi chính SAM hoặc pose đang được đánh giá. Không dùng góc camera thứ hai hoặc ảnh tương lai làm đầu vào B1.

## Dữ liệu cần tự xây dựng

### Gói A · Chuỗi bằng chứng có đáp án

Tạo các bản ghi theo object_id gồm t, trạng thái trước, IN/OUT/UNKNOWN, nguồn OUT, tín hiệu đứt luồng, start, kết quả y, mở và đóng dự kiến. Người viết test quy định đáp án bằng tay theo bảng §4, không lấy đầu ra chương trình cần kiểm tra làm chuẩn. Thêm chuỗi người–vật có đoạn trùng thời gian để kiểm tra gộp lịch sử. Chi phí thấp, không cần quay.

- Tâm trên biên và lệch một pixel. q lần lượt 0,49, 0,50 và 0,51 với thứ tự trước–sau đã biết. Dùng mask nhân tạo có số pixel chính xác cho ca bằng ngưỡng.
- OUT ít hơn, bằng và quá τ. Với τ = 3 giây và OUT từ 5, lần lấy mẫu đầu sau 8 là 8,12 thì báo ở 8,12. Đổi nguồn OUT liên tục không khởi động lại đồng hồ.
- UNKNOWN giữa hai chuỗi OUT, mất tín hiệu không có frame, FPS thay đổi, góc camera lệch, đang No rồi mất hình, thấy nhầm vật rồi mới thấy đúng vật. Không phát lặp.
- Hai vật cùng lớp, dùng chung Z nhưng τ khác nhau. Cùng một người lặp tương tác và hai người luân phiên. Kiểm tra end rỗng khi đoạn đang hoạt động và hộp người đúng timestamp.

### Gói B · Video hiện trường có kiểm soát

Kế hoạch thử nghiệm đề xuất, chưa phải kích thước mẫu tối thiểu. Mọi lượt đều bắt đầu khi vật rõ và đứng yên, có đoạn trước tương tác và sau đủ dài để kiểm tra τ và phục hồi. Quay theo phiên rồi đánh dấu lượt, không cắt và khởi tạo lại giữa mỗi hành động.

| Ca §7 | Dữ liệu cần quay riêng | Dữ liệu tham khảo | Nhãn quyết định cần bổ sung |
|---|---|---|---|
| 01 | Người phía sau và người phía trước có hộp giao gần giống nhau | InstaOrder | Thứ tự và người âm, không gán nhầm |
| 02 | Chạm vật tĩnh, tay lướt sát và chạm mặt bàn | RetailAction, Hands23 | Tay nào, tiếp xúc thật, khoảng vật đứng yên |
| 03 | Đẩy hoặc cầm vật di chuyển bên trong Z | ChildPlay-Hand, DexYCB | Cặp tay–vật, quỹ đạo riêng, PICK_UP trong khi Yes |
| 04 | Che khoảng 60%, mở ra vật còn nguyên | OVIS, Real-VAS | S, phần che theo người, q và ID sau che |
| 05 | Che kín lâu hơn τ với ba kết cục giữ nguyên, dịch trong Z và lấy đi | SERD, CAVIAR | Mốc vật thật rời nếu biết, mốc đầu xác minh được vùng trống, đoạn chỉ xác nhận được che |
| 06 | Mang sang bàn ngoài Z nhưng vẫn trong ảnh | SERD, MEVA | ID xuyên vị trí, tâm và thời gian OUT liên tục |
| 07 | Vật tự lăn hoặc rơi, có người gần nhưng không chạm | Tự quay | OUT không có tác nhân, không ép PICK_UP |
| 08 | Ra rồi về trước τ, đối chứng vừa qua τ | Tự quay | PTS sát ngưỡng, đợt không được mở và đợt phải mở |
| 09 | Sau khi No, đưa chính vật về trong vùng, đặt đúng biên và lệch biên | RetailAction Put chỉ là gợi ý | Danh tính vật, thời điểm xác nhận lại và đóng đúng một lần |
| 10 | Tráo hai vật cùng mẫu sau che, lần lượt bắt đầu ở Yes và No | SERD, InsDet | ID vật lý, khả năng phân biệt từ camera, giữ kết quả khi mơ hồ |

**Đề xuất pilot** gồm 10 nhóm × 3 cấu hình × 4 lượt = 120 lượt chính. Dùng ba cấu hình khác nhau về góc, khoảng cách hoặc ánh sáng. Mỗi cấu hình có ít nhất một cặp vật giống nhau, đồ trơn và đồ có họa tiết. Phân bổ bốn lượt cho biến thể dương, âm và sát biên tùy nhóm. Thêm 3 nhóm khó × 3 cấu hình × 4 lượt = 36 lượt gồm hai người che cùng lúc, trao tay có người gần hơn và hai vật dùng chung Z. Tổng 156 lượt có kịch bản. Ghi thêm các đoạn mất hình, rung camera và thay đổi ánh sáng trên bản sao, giữ chung split với video gốc.

Nếu có ba góc độc lập, dùng hai cấu hình phát triển và một cấu hình giữ kín để kiểm tra sơ bộ. Nếu cùng camera thì tách theo ngày, phiên và vật lý, ghi giới hạn tổng quát hóa. Không dùng cùng lượt đa góc ở hai split. 156 lượt dùng tìm lỗi và ước lượng chi phí, không đủ để tuyên bố đạt chỉ tiêu hiếm. Sau pilot, mở rộng theo số sự kiện thật từng nhãn và số ca khó, không theo số frame.

### Gói C · Phiên âm dài và dữ liệu không xác định

Đề xuất khởi đầu 3 cấu hình × 4 giờ = 12 giờ camera liên tục. Ghi cả lúc ít hoạt động, đông người, thay đổi sáng, lau bàn, tay đi ngang, vật khác được đặt cạnh, chủ rời đi nhưng vật còn đó. Người gán phải duyệt toàn bộ khoảng tính giờ. Nếu có sự kiện thật thì gán và giữ, không xóa chỉ để tập âm sạch. Tránh tính lặp thời lượng của nhiều vật trên cùng một camera.

Với giả định số báo sai theo Poisson đồng nhất và độc lập, khi quan sát 0 lỗi trong T giờ, cận trên một phía 95% là −ln(0,05)/T ≈ 3/T. 12 giờ không lỗi vẫn có cận khoảng 0,25 lỗi/giờ. Để cận xuống 0,05 cần khoảng 60 giờ không lỗi. Đây là ví dụ lập kế hoạch, không đặt ngưỡng nghiệm thu. Nếu lỗi tập trung theo phiên hoặc ánh sáng, báo riêng từng điều kiện và tăng số phiên độc lập.

### Gói D · Nhãn trung gian cho tập chẩn đoán

Không cần vẽ mask từng pixel cho toàn bộ 12 giờ. Trước tiên gán registry, mốc vùng, đoạn mất quan sát, sự kiện và quỹ đạo người liên quan trên tất cả phiên chấm. Chọn đoạn quanh biên, che và tiếp xúc để gán dày. Báo thời lượng có nhãn dày và chỉ chấm metric trung gian trên phần này. Không chọn riêng những đoạn B1 đã báo.

| Bảng đề xuất | Trường cần lưu |
|---|---|
| sessions | session_id, camera_id, split, kích thước, PTS, khoảng mất tín hiệu, thời gian hợp lệ và phiên bản nhãn |
| registry | object_id trong phiên, physical_id nội bộ, Z, t₀, B⁰, mẫu rõ, τ, vật muốn đăng ký bị bỏ sót |
| object_observations | t, ID thật nếu biết, hộp toàn vật, mask lộ, S toàn hình, độ chắc từng trường, lý do chưa rõ, vùng đủ rõ hay còn vị trí ẩn |
| persons | t, person_gt_id, hộp, mask, tay trái/phải, cổ tay, khuỷu và visibility khi cần |
| pairs | t, người, vật, tay, tiếp xúc, chuyển động vật độc lập, đồng chuyển động, thứ tự che, mask phần ở trước, q hoặc khoảng q |
| intervals | người, vật, nhãn, start, end, chuỗi hộp người, khoảng không thể phân xử, cờ đoạn bị cắt đầu hoặc cuối |
| evidence và alerts | t, IN/OUT/UNKNOWN, nguồn OUT, thời điểm vật lý, mốc có bằng chứng, thời điểm đủ τ, đóng, lý do giữ trạng thái |

**Quy trình chuẩn hóa nhãn.** Người thứ nhất xem đúng góc đầu vào theo thứ tự thời gian và đánh dấu mốc đầu đủ bằng chứng. Người thứ hai dùng kịch bản hoặc góc phụ để xác minh sự thật vật lý riêng. Không dùng hiểu biết hậu nghiệm để đưa mốc xác nhận sớm lên. Hai người gán độc lập các ca sát ngưỡng, tráo vật và một mẫu ngẫu nhiên các ca còn lại. Phân xử sai biệt về ID, biên đoạn và q trước khi khóa test. Nếu chỉ biết đã lấy nhưng camera không cho thấy tay và vật cùng đi, không tạo PICK_UP dương từ kịch bản.

Với vật tĩnh, lấy mask rõ cùng tư thế làm S sau căn chỉnh. Đối với vật chuyển động bị che, dùng góc hỗ trợ có hiệu chuẩn hoặc ước lượng có khoảng bất định. Nếu khoảng q cắt 0,5, để chưa xác định thay vì gán nhãn cứng. Thu cảnh có sự đồng ý của người tham gia, chỉ dùng mã trong phiên khi xuất lịch sử và giới hạn quyền truy cập video gốc.

## Điều kiện cho phép báo cáo điểm toàn hệ thống

- **Trước khi nhận một dataset** kiểm tra giấy phép, phiên bản, quyền truy cập nhãn, một mẫu có tương tác và một mẫu âm. Đối chiếu timestamp với video, độ phủ actor, ID vật, số frame có nhãn và các đoạn bỏ qua. Nếu thiếu, hạ phạm vi chấm về đúng tác vụ có nhãn. Không đưa video cùng nguồn tái sử dụng trong ASODds hoặc các benchmark khác sang split khác.
- **Vùng** dựng đợt chuẩn từ bằng chứng đã duyệt, đối chiếu một-một theo vật và thời gian. Báo precision, recall, F1, số báo sai/giờ camera, lặp, đóng nhầm và tỷ lệ đóng đúng. Tách độ trễ từ mốc vật lý nếu biết và mốc quan sát được. Tách ca đang mở lúc hết phiên khỏi lỗi không đóng.
- **Tương tác** ghép người theo chuỗi hộp, sau đó ghép đoạn một-một cùng vật, người, nhãn theo tIoU đã chốt trên validation. Báo precision, recall, F1 từng nhãn, nhầm người phía sau và số lần phân mảnh. Không suy âm từ đoạn chưa gán.
- **Chống từ chối quá mức** báo tỷ lệ và chuỗi UNKNOWN dài nhất, số sự kiện thật bỏ sót và độ phủ nhãn. So đầu ra từng tiền tố video để kiểm tra tính online. Chạy cùng phiên trên phần cứng đích để đo FPS, p95, trễ cảnh báo và frame rơi.
- **Chỉ chấm đủ B1** khi cùng một phiên có registry và thời gian hợp lệ, bằng chứng vùng, track người, nhãn tương tác đầy đủ trong khoảng chấm và phương án xử lý không xác định. Các phép đo module từ các dataset khác nhau không thể ghép lại thành F1 toàn B1.

## Nguồn bổ sung và phạm vi tìm

Tìm theo nhóm từ khóa tiếng Anh về “stolen removed stationary object dataset”, “person picks up object surveillance annotations”, “retail take put touch”, “instance detection multi-view reference”, “long term tracking absent”, “video amodal segmentation occlusion order”, “hand contact first object” và “point tracking occlusion”. Ưu tiên tài liệu tác giả, kho dữ liệu, bài gốc và schema. Giữ bộ có thể chấm ít nhất một đầu ra hoặc có kịch bản gần đặc tả. Loại bản sao không bổ sung nhãn và bộ chỉ phân loại bất thường ở mức clip. Không tuyên bố khảo sát đầy đủ mọi dataset. Liên kết từng dòng là nguồn chính.

- S1 · [Liao và cộng sự, SERD, Hình 6–8](https://www.tnt.uni-hannover.de/papers/data/1230/isprs-annals-IV-1-W1-19-2017.pdf)
- S2 · [NIST ActEV và từ điển hoạt động](https://actev.nist.gov/SRL), [kho nhãn MEVA](https://gitlab.kitware.com/meva/meva-data-repo)
- S3 · [RetailAction, bài ICCVW 2025](https://openaccess.thecvf.com/content/ICCV2025W/RetailVision/papers/Mazzini_RetailAction_Dataset_for_Multi-View_Spatio-Temporal_Localization_of_Human-Object_Interactions_in_ICCVW_2025_paper.pdf), [ghi chú định dạng và lọc dữ liệu](https://huggingface.co/datasets/Voxel51/RetailAction)
- S4 · [Bảng 4 về các tập giám sát có vật bị lấy](https://www.mdpi.com/1424-8220/18/12/4290), [danh sách clip CAVIAR](https://groups.inf.ed.ac.uk/vision/DATASETS/CAVIAR/CAVIARDATA1/)
- S5 · [LVOS dài hạn](https://arxiv.org/abs/2404.19326)
- S6 · [MOVi-MC-AC, trang dữ liệu](https://huggingface.co/datasets/Amar-S/MOVi-MC-AC)
- S7 · [ChildPlay-Hand, định nghĩa pha thao tác](https://arxiv.org/abs/2409.09319)
- S8 · [HOI-DETR, nhãn Hands23 hiệu chỉnh](https://github.com/AhmadDarKhalil/HOI-DETR)
- S9 · [Real-VAS, mã tạo và đánh giá](https://github.com/finlay-hudson/Real-VAS)
