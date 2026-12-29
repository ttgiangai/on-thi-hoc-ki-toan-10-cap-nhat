# File mẫu bổ sung câu hỏi vào ngân hàng

Mỗi câu bắt đầu bằng dòng `## Câu` và ghi đủ các trường dưới đây.
Công thức viết dạng LaTeX trong `$...$`, ví dụ $\vec{AB}$, $\sqrt{3^2+4^2}=5$.
Loại câu: `trac-nghiem` (mc) | `dung-sai` (tf) | `tra-loi-ngan` (sa) | `tu-luan` (tl).
Chương: 1–5. Bài: 1–14.

Quy tắc kiểm tra khi đọc file ở trang giáo viên:

- Trắc nghiệm (mc): đủ 4 phương án A, B, C, D; đáp án là một chữ A/B/C/D.
- Đúng/sai (tf): đủ 4 ý a, b, c, d; đáp án 4 ký tự Đ/S theo thứ tự a–d, ví dụ `ĐĐSĐ`.
- Trả lời ngắn (sa): đáp án đúng 4 ký tự, tính cả dấu trừ `-` và dấu phẩy thập phân
  nếu có, ví dụ `-2,5` hoặc `12,5`. Không ghi đơn vị, không ghi dấu `$...$` quanh đáp án.
- Tự luận (tl): ghi đáp án tóm tắt và lời giải; thang điểm ghi thêm nếu có.
- Câu thiếu đáp án, thiếu phương án/ý hoặc đáp án trả lời ngắn sai độ dài sẽ bị báo đỏ
  và không được thêm vào ngân hàng; chỉ câu hợp lệ mới được thêm.

Lưu ý giới hạn: câu bổ sung đọc từ file này chỉ lưu trên thiết bị/trình duyệt của giáo viên
(localStorage), chưa tự đồng bộ lên Google Sheets hay GitHub và học sinh ở máy khác chưa
thấy. Hãy xuất sao lưu JSON ở trang giáo viên để giữ và chuyển máy.

## Câu
- Chương: 4
- Bài: 8
- Loại: trac-nghiem
- Mức độ: Thông hiểu
- Đề: Cho $\vec{u}=(3;4)$. Độ dài $|\vec{u}|$ bằng
- A: $7$
- B: $5$
- C: $12$
- D: $\sqrt{7}$
- Đáp án: B
- Lời giải: $|\vec{u}|=\sqrt{3^2+4^2}=\sqrt{25}=5$.

## Câu
- Chương: 3
- Bài: 6
- Loại: dung-sai
- Mức độ: Vận dụng
- Đề: Cho tam giác $ABC$ có $a=13$, $b=14$, $c=15$. Xét tính đúng sai:
- a: Nửa chu vi $p=21$.
- b: $\cos A=0{,}6$.
- c: Diện tích $S=80$.
- d: Bán kính đường tròn ngoại tiếp $R=8{,}125$.
- Đáp án: ĐĐSĐ
- Lời giải: $p=(13+14+15)/2=21$; $\cos A=(14^2+15^2-13^2)/(2\cdot14\cdot15)=0{,}6$; $S=\sqrt{21\cdot8\cdot7\cdot6}=84$ nên ý c sai; $R=abc/(4S)=2730/336=8{,}125$.

## Câu
- Chương: 4
- Bài: 7
- Loại: tra-loi-ngan
- Mức độ: Thông hiểu
- Đề: Cho $A(-6;1)$ và $B(1;3)$. Hoành độ trung điểm $I$ của đoạn thẳng $AB$ bằng bao nhiêu?
- Đáp án: -2,5
- Lời giải: Hoành độ trung điểm $I$ là $\dfrac{-6+1}{2}=-2{,}5$. Đáp án gồm đúng 4 ký tự: dấu trừ, chữ số 2, dấu phẩy và chữ số 5.

## Câu
- Chương: 2
- Bài: 4
- Loại: tu-luan
- Mức độ: Vận dụng
- Đề: Tìm giá trị lớn nhất của $F=3{,}5x+2y$ với $x+y\le100$, $2x+y\le120$, $x\ge0$, $y\ge0$.
- Đáp án: $F_{\max}=230$ tại $(x;y)=(20;80)$.
- Lời giải: Miền nghiệm là tứ giác $O(0;0)$, $A(0;100)$, $B(20;80)$, $C(60;0)$. $F$ tại các đỉnh lần lượt $0$, $200$, $230$, $210$ nên lớn nhất $230$ tại $B$.
- Thang điểm: Vẽ miền nghiệm 0,4; tính $F$ tại đỉnh 0,4; kết luận 0,2.
