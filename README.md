# VGA Mini Paint điều khiển bằng chuột PS/2 (Arty A7-35T)

Báo cáo và mã nguồn đồ án học phần **Thực tập cơ sở 2** – Học viện Kỹ thuật Mật mã.

## Thông tin đồ án
- **Sinh viên thực hiện:** Nguyễn Thế Vinh (DT070250)
- **Giảng viên hướng dẫn:** ThS. Nguyễn Thanh Ngọc
- **Kit phần cứng:** Digilent Arty A7-35T (`xc7a35ticsg324-1L`)
- **Ngoại vi:** Pmod VGA (`JB`, `JC`), Pmod PS/2 (`JD`)
- **Công cụ:** Xilinx Vivado 2025.2, Overleaf (LaTeX)
- **Video demo thực tế:** [Xem video hoạt động trên Google Drive](https://drive.google.com/drive/folders/1PEEvUyFJ923GFLCVQIC73fjoGee2764r)

## Cấu trúc thư mục
- `BAO_CAO_TTCS2.zip` – Mã nguồn LaTeX báo cáo hoàn chỉnh (`main.tex`, ảnh thực tế `1.jpg`, `2.jpg`, logo)
- `vga_mini_paint.srcs/` – Thư mục source của project Vivado
- `top_vga_paint.v` – Module đỉnh tích hợp toàn hệ thống
- `vga_sync.v` – Khối tạo xung đồng bộ VGA chuẩn `640x480 @ 60 Hz`
- `ps2_mouse.v` – Khối giao tiếp chuột PS/2 hai chiều (gửi lệnh `0xF4`, giải mã gói 3 byte)
- `paint_bram.v` – Bộ nhớ khung hình Block RAM (`320x240 x 3-bit`, 8 màu cơ bản)
- `a7_35t_pinout.xdc` – File ràng buộc chân vật lý trên kit Arty A7-35T (`clk = E3`, `rst = D9`, `btn_clear = C9`, `ps2_data = D4`, `ps2_clk = D3`, Pmod VGA tại `JB`/`JC`)

## Kết quả thực thi trên Vivado
- **LUT:** 244 | **Flip-Flop (FF):** 168 | **BRAM:** 9
- **WNS:** `2.695 ns` | **TNS:** `0.000 ns` | **WHS:** `0.150 ns` | **THS:** `0.000 ns`

## Chức năng chính
- Xuất hình ảnh VGA chuẩn `640x480 @ 60 Hz` qua Pmod VGA.
- Di chuyển con trỏ chuột PS/2 mượt, bị chặn đúng biên màn hình.
- Chọn màu trên thanh công cụ 8 màu, vẽ tự do trên vùng Canvas.
- Xóa toàn màn hình nhanh bằng nút nhấn vật lý `BTN1` (`C9`).
