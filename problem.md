# AI_22 · RODR-AE

**Giám sát vật thể đã đăng ký và nhận diện tương tác giữa người với vật thể**

Tên tiếng Anh đề xuất cho RODR-AE là *Registered Object Displacement and Removal – Associated Events*. Nhóm nghiệp vụ ban đầu là phát hiện vật thể tĩnh bằng so sánh nền và liên kết người gần nhất.

## 1. Định nghĩa và mục tiêu

Cho một luồng video từ camera cố định và một tập vật thể ban đầu đứng yên do người vận hành chọn, hệ thống theo dõi từng vật thể theo thời gian, xác định vật còn trong vùng cho phép hay không và lưu lịch sử những người có tương tác quan sát được với vật. Khi có đủ bằng chứng vật đã rời vùng liên tục trong thời gian quy định, hệ thống phát một cảnh báo cho vật đó. Cảnh báo kết thúc khi xác nhận đúng vật đã trở lại vùng.

Mỗi vật thể có hai đầu ra độc lập.

1. **Trạng thái vùng** trả lời “Vật thể đã đăng ký có còn trong vùng cho phép không?” bằng Yes hoặc No.
2. **Lịch sử tương tác** cho biết người nào trong video đã chạm, lấy hoặc che khuất vật, vào lúc nào và ở đâu trong ảnh.

## 2. Input - Registry

Video gồm các khung hình có dấu thời gian tăng dần. Tại thời điểm t, hệ thống chỉ sử dụng dữ liệu đến t. Giả định góc nhìn ổn định trong một phiên giám sát và mọi tọa độ được quy về cùng hệ màu.

### Quy trình đăng ký

1. Người vận hành khoanh vùng quét Z trên hình ảnh camera. Bộ phát hiện, chẳng hạn YOLO, đề xuất các vật thể trong vùng này.
2. Người vận hành chọn từng vật cần giám sát khi vật đứng yên, nhìn rõ và khung bao đúng. Chỉ đăng ký vật được chọn có tâm khung bao thuộc Z, kể cả trên biên. Với quy trình này, phạm vi đăng ký phụ thuộc khả năng của bộ phát hiện.
3. Hệ thống tạo một mã riêng cho mỗi vật, lưu quan sát ban đầu, lưu vùng Z đã khoanh và hiển thị lại vùng này để người vận hành kiểm tra trước khi kích hoạt.
4. Khi kích hoạt, trạng thái của vật là Yes, lịch sử rỗng và chưa có cảnh báo. Hệ thống tiếp tục theo dõi cả khi vật đi khỏi vùng quét nếu vẫn còn trong ảnh.

| Dữ liệu | Kiểu và ý nghĩa |
|---|---|
| object_id | Mã ổn định của vật trong phiên, độc lập với mã tạm của tracker |
| t₀ | Thời điểm đăng ký thành công |
| Bᵢ⁰ | Khung bao ban đầu dạng (cx₀, cy₀, w₀, h₀), chiều rộng và chiều cao dương, đơn vị pixel |
| Aᵢ | Ảnh mẫu hoặc đặc trưng tham chiếu để đối chiếu đúng cá thể sau gián đoạn |
| Z | Vùng quét do người vận hành khoanh trên ảnh ban đầu, đồng thời là vùng cho phép cố định trong phiên |
| τᵢ | Thời gian cần xác nhận liên tục trước khi báo vật rời vùng, tính bằng giây, τᵢ > 0 |

Mọi vật được chọn trong cùng lần quét dùng chung vùng Z. Mỗi object_id có thời gian xác nhận, trạng thái, lịch sử tương tác và cảnh báo riêng.

## 3. Quy tắc hình học

Vùng cho phép chính là vùng Z đã khoanh khi đăng ký. Khung bao ban đầu chỉ mô tả vật. Chuyển động hoặc thay đổi kích thước khung bao không làm thay đổi Z.

Xét tâm I = (cx, cy) của khung bao hiện tại của đúng vật đã đăng ký. Tâm nằm trong hoặc trên biên Z được tính là trong vùng. Tâm nằm ngoài Z được tính là ngoài vùng, kể cả khi một phần khung bao vẫn giao Z. Việc mở cảnh báo tuân theo thời gian xác nhận ở mục 4.

Ví dụ, nếu người vận hành khoanh hình chữ nhật Z = [400, 600] × [240, 360], tâm (600, 300) vẫn thuộc Z và tâm (601, 300) đã ra ngoài Z.

## 4. Từ quan sát đến cảnh báo

Phân biệt bằng chứng ở một thời điểm với kết quả đã xác nhận. Hệ thống có thể dùng ba loại bằng chứng nội bộ sau.

| Bằng chứng | Điều kiện |
|---|---|
| Trong vùng | Xác minh được đúng vật và tâm thuộc Z |
| Ngoài vùng | Xác minh được đúng vật có tâm ngoài Z, hoặc quan sát đủ rõ vùng cho phép và xác nhận vật gốc đã vắng mặt |
| Chưa đủ bằng chứng | Che khuất, mất dấu, nhận dạng mơ hồ, mất hình hoặc góc nhìn không còn khớp với lúc đăng ký |

So sánh nền tại vị trí cũ có thể cho thấy vật đã di chuyển. Nếu vật vẫn có thể nằm ở vị trí khác trong Z thì riêng thay đổi này chưa đủ để xác nhận rời vùng. Tương tự, mất tracking kéo dài không tự chứng minh vật đã bị lấy.

### Quy tắc chuyển trạng thái

| Trạng thái trước | Quan sát | Kết quả và hành động |
|---|---|---|
| Yes | Trong vùng | Giữ Yes, hủy lần chờ xác nhận đang có |
| Yes | Ngoài vùng chưa đủ τᵢ | Giữ Yes, tiếp tục chờ |
| Yes | Ngoài vùng liên tục đủ τᵢ | Chuyển No, mở một cảnh báo |
| No | Ngoài vùng | Giữ No, không phát lặp |
| No | Trong vùng và xác minh được đúng vật | Chuyển Yes, đóng cảnh báo |
| Bất kỳ | Chưa đủ bằng chứng | Giữ kết quả đã xác nhận và tình trạng cảnh báo hiện có |

**Quy ước đề xuất cho khoảng mất quan sát.** Khi bằng chứng bị gián đoạn trong lúc chờ xác nhận, hủy bộ đếm và bắt đầu lại từ quan sát ngoài vùng đáng tin cậy tiếp theo. Không tính thời gian mất tín hiệu vào τᵢ. Nếu đã mở cảnh báo thì mất tín hiệu không đóng cảnh báo. Nên lưu thời điểm quan sát tin cậy gần nhất để phân biệt kết quả được giữ lại với quan sát mới.

Dùng thời gian video thay cho số frame. Gọi tₛ là thời điểm đầu của chuỗi bằng chứng ngoài vùng liên tục. Cảnh báo được phát tại quan sát đầu tiên có t − tₛ ≥ τᵢ. Nếu quá trình lấy bị che hoàn toàn, tₛ có thể muộn hơn thời điểm lấy thực tế.

**Ví dụ với τ = 3 giây.** Vật bị che từ giây 5 đến trước giây 12. Từ giây 12 vùng đã rõ và được xác nhận trống liên tục. Tại giây 15, hệ thống chuyển sang No nếu có quan sát ở thời điểm đó. Khi đúng vật quay lại vùng ở giây 20, trạng thái trở về Yes. Nếu vật còn nguyên khi hết che ở giây 12, trạng thái duy trì Yes suốt đoạn video.

## 5. Nhận diện và lưu lịch sử tương tác

Xét từng cặp người và vật theo thời gian. Mã người dùng để nối các quan sát trong video, không xác định danh tính cá nhân ngoài đời. Khoảng cách gần hoặc hai khung bao giao nhau chỉ giúp tìm ứng viên. Người đứng phía sau vật, không tiếp xúc và không che vật, không được ghi vào lịch sử.

| Nhãn | Bằng chứng cần có | Trường hợp loại trừ |
|---|---|---|
| TOUCH · Chạm | Có bằng chứng tay tiếp xúc vật và vật đứng yên trong khoảng tiếp xúc xét đến | Tay chỉ đi ngang qua ảnh của vật hoặc ở gần vật |
| PICK_UP · Lấy | Có bằng chứng tay tiếp xúc vật, sau đó tay và vật cùng di chuyển nhất quán trong một khoảng thời gian | Vật tự di chuyển, tay đi qua hoặc chỉ có người đứng gần |
| OCCLUDE · Che khuất | Người ở phía trước vật theo hướng nhìn camera và che **trên 50%** diện tích vật, kể cả che toàn bộ | Người đứng sau, chỉ giao khung bao hoặc che đúng 50% trở xuống |

Theo quy ước của đề tài, PICK_UP mô tả tiếp xúc kèm đồng chuyển động. Không yêu cầu chứng minh vật đã được nâng khỏi mặt đỡ hoặc đã rời Z. Vật đứng yên được đánh giá theo chuyển động cục bộ qua các frame, độc lập với ngưỡng vùng. Vật có thể chuyển động đáng kể bên trong Z.

### Tỷ lệ che khuất

Gọi $Sᵢ(t)$ là vùng ảnh ước lượng của toàn bộ vật nếu không bị che tại thời điểm t. Gọi $Fⱼᵢ(t)$ là phần ảnh của người $j$ được xác định nằm trước vật $i$. Tỷ lệ che do người $j$ gây ra là

$$
q_{ij}(t)=\frac{|S_i(t)\cap F_{ji}(t)|}{|S_i(t)|}.
$$

Chỉ gán OCCLUDE cho người j khi có đủ căn cứ về thứ tự trước–sau và $qᵢⱼ > 0,5$. Mẫu số là diện tích vật dự kiến khi nhìn rõ. Không dùng IoU giữa hai khung bao để thay thế đại lượng này. Nếu nhiều người cùng che khiến vật không định vị được, có thể giữ trạng thái vùng dù chưa đủ căn cứ gán OCCLUDE cho riêng ai. Không gắn OCCLUDE cho người nhưng phải cập nhật NO cho trạng thái của vật.

### Ghi nhận theo khoảng thời gian

- Mỗi vật có danh sách tương tác riêng. Cùng một người có thể xuất hiện nhiều lần ở các khoảng khác nhau.
- Gộp các quan sát liên tiếp của cùng người, cùng vật và cùng nhãn thành một đoạn. Lưu chuỗi khung bao người gắn với thời gian để truy lại diễn biến.
- Không suy ra PICK_UP chỉ vì vật biến mất sau khi một người che khuất. Nếu chỉ xác nhận được che khuất, chỉ ghi OCCLUDE. Không ép gán người gần nhất cho cảnh báo.

## 6. Output

Tại thời điểm t, kết quả nghiệp vụ của vật i là cặp $Oᵢ(t) = (yᵢ(t), Hᵢ(t))$.

| Trường | Kiểu | Nội dung |
|---|---|---|
| $yᵢ(t)$ | boolean | true = Yes, false = No, theo kết quả xác nhận gần nhất |
| $Hᵢ(t)$ | danh sách | Các đoạn tương tác của vật từ khi đăng ký đến t, có thể rỗng |

Cấu trúc lưu trữ đề xuất cho mỗi phần tử lịch sử gồm person_track_id, nhãn tương tác, thời điểm bắt đầu, thời điểm kết thúc và danh sách (thời điểm, khung bao người). Thời điểm kết thúc để trống khi tương tác còn diễn ra. Mọi khung bao dùng cùng quy ước tâm, chiều rộng và chiều cao.

Ví dụ một vật vẫn trong vùng dù đã có người chạm vào nó. Thời gian tính bằng giây từ đầu phiên, chuỗi khung bao được rút gọn.

~~~json
{
  "object_id": "obj_01",
  "in_zone": true,
  "interactions": [
    {
      "person_track_id": "p_07",
      "type": "TOUCH",
      "start_s": 4.0,
      "end_s": 4.8,
      "person_boxes": [
        {"time_s": 4.0, "bbox": [420, 280, 160, 380]},
        {"time_s": 4.8, "bbox": [425, 280, 160, 380]}
      ]
    }
  ]
}
~~~

Nhật ký cảnh báo được suy ra từ các lần đổi trạng thái. Mỗi bản ghi nên có mã vật, thời điểm bắt đầu có bằng chứng ngoài vùng, thời điểm phát cảnh báo và thời điểm đóng nếu đã khôi phục. Không cần phân loại đầu ra vùng thành DISPLACED, REMOVED hay RETURNED. Nhãn tương tác thuộc lịch sử riêng.

## 7. Tình huống kiểm thử bắt buộc theo định nghĩa

| Tình huống | Kết quả vùng, giả sử ban đầu Yes | Lịch sử cần ghi nếu đủ bằng chứng |
|---|---|---|
| Người đứng sau, khung người giao khung vật | Yes | Không ghi |
| Tay chạm, vật đứng yên | Yes | TOUCH |
| Tay và vật cùng di chuyển, tâm vẫn trong vùng | Yes | PICK_UP |
| Người che 60%, hết che vật còn nguyên | Yes | OCCLUDE |
| Che toàn bộ lâu hơn τᵢ, sau đó thấy vùng trống | Giữ Yes khi bị che, No sau khi xác nhận trống đủ τᵢ | OCCLUDE, không tự suy ra PICK_UP |
| Mang vật sang bàn bên cạnh ngoài vùng, vẫn thấy trên camera | No sau τᵢ | PICK_UP nếu thấy tiếp xúc và cùng chuyển động |
| Vật tự rơi ra ngoài vùng đủ lâu | No | Không gán người |
| Tâm ra ngoài rồi trở lại trước τᵢ | Yes, không mở cảnh báo | Ghi tương tác thực tế nếu có |
| Vật đã gây cảnh báo và được đưa về đúng vùng | No rồi Yes, đóng cảnh báo một lần | Ghi tương tác quan sát được |
| Sau gián đoạn thấy vật tương tự nhưng không xác minh được | Giữ trạng thái gần nhất | Không suy diễn thay thế hay người lấy |

## 8. Đánh giá và các tham số cần hiệu chỉnh

Đánh giá độc lập hai nhiệm vụ trên video liên tục, gồm cả các đoạn dài không có sự kiện. Dữ liệu gán nhãn cần có mã vật, vùng đăng ký, thời điểm ra vào, khoảng không quan sát được, mã người, khung bao và khoảng thời gian của từng tương tác. Tách các đoạn không xác định được sự thật khỏi các mẫu âm tính.

- **Giám sát vùng** đo precision, recall, F1 theo đợt cảnh báo, số báo sai trên mỗi giờ camera, độ trễ phát hiện, cảnh báo lặp và khả năng đóng đúng khi vật quay về. Ghép một đối một theo mã vật và khoảng thời gian. Báo cáo riêng độ trễ từ lúc thực sự ra ngoài nếu biết và từ lúc bắt đầu quan sát được bằng chứng.
- **Tương tác** đo precision, recall và F1 riêng cho từng nhãn, kiểm tra đúng cặp người–vật và mức chồng lấn thời gian. Đối chiếu người bằng quỹ đạo khung bao khi mã tracker khác mã gán nhãn. Kiểm tra riêng lỗi ghi nhầm người phía sau.

Các giá trị τᵢ, dung sai đứng yên, điều kiện xác nhận tiếp xúc và đồng chuyển động, độ tin cậy nhận dạng, khoảng gián đoạn video cho phép, quy tắc ghép khi đánh giá và chỉ tiêu nghiệm thu định lượng cần được hiệu chỉnh hoặc thống nhất trên dữ liệu thực tế. Các số trong ví dụ chỉ minh họa. Ngưỡng che khuất trên một nửa và phép kiểm tra tâm trên biên đã được xác định trong phạm vi bài toán.
