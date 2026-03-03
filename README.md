Real-Time ASL Recognition System: YOLOv12x & RT-DETR
Dự án này tập trung vào việc triển khai và so sánh các mô hình Object Detection (Phát hiện đối tượng) tiên tiến nhất hiện nay là YOLOv12x và RT-DETR để nhận diện bảng chữ cái Ngôn ngữ ký hiệu Mỹ (ASL) trong môi trường thời gian thực.

Thay vì chỉ phân loại ảnh tĩnh, hệ thống này được thiết kế để tự động phát hiện vị trí bàn tay và phiên dịch ký hiệu trực tiếp từ luồng video (webcam).

🚀 Tính năng nổi bật
Phát hiện đa đối tượng: Nhận diện và bao khung (bounding box) bàn tay thực hiện ký hiệu ASL.

Tối ưu thời gian thực: * YOLOv12x: Đạt tốc độ xử lý 25.82 FPS với độ ổn định cao (85.99%).

RT-DETR: Kiến trúc Transformer thời gian thực cho độ chính xác ổn định trong các điều kiện ánh sáng phức tạp.

Khả năng tổng quát hóa: Mô hình được tinh chỉnh để giảm thiểu hiện tượng "sụp đổ độ chính xác" khi chuyển từ phòng thí nghiệm ra môi trường thực tế.

📊 Mô hình triển khai
Trong hệ thống này, chúng tôi tập trung vào hai kiến trúc chủ chốt:

YOLOv12x (Attention-centric): Sử dụng cơ chế chú ý (attention) giúp mô hình tập trung tốt hơn vào các chi tiết nhỏ của ngón tay. Đây là mô hình cho sự cân bằng tốt nhất giữa độ trễ và độ chính xác.

RT-DETR (Real-Time DEtection TRansformer): Loại bỏ nhu cầu về NMS (Non-Maximum Suppression), giúp quá trình suy luận mượt mà hơn trên các dòng video.

📁 Dữ liệu huấn luyện
Hệ thống sử dụng bộ dữ liệu ASL Alphabet từ Kaggle (tác giả Akash Nagaraj).

Số lượng: 87,000 ảnh huấn luyện.

Các lớp (29): A-Z, SPACE, DELETE, và NOTHING.

👥 Nhóm tác giả:

Ngô Bình Xuyên, Phan Tôn Lộc Nguyên, Nguyễn Quốc Việt, Lê Thanh Đạo.

Giảng viên hướng dẫn: Lê Thị Vĩnh Thanh.
![Recording-2025-11-16-154042 (1)](https://github.com/user-attachments/assets/9d13d8e9-d0a7-4ad8-b97a-18d086f27c32)

