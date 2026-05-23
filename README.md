# Zynq Interrupt System - PYNQ-Z2

## Mô tả
Thiết kế hệ thống Zynq SoC sử dụng **Hardware Interrupts** trên board **PYNQ-Z2** với Vivado/Vitis 2022.2.

Hệ thống bao gồm:
- **AXI GPIO** cho Push Buttons (nguồn interrupt)
- **AXI GPIO** cho LEDs (hiển thị output)
- **AXI Timer** (nguồn interrupt thứ 2)
- **Concat IP** để ghép nối nhiều nguồn interrupt
- **ZYNQ7 Processing System** (ARM Cortex-A9)

## Chức năng
- Nhấn **push buttons** → bộ đếm tăng theo giá trị tương ứng → hiển thị trên LED dạng nhị phân
- **Timer** tự động tăng bộ đếm thêm 1 sau mỗi 3 lần hết hạn
- Cả hai nguồn interrupt hoạt động đồng thời thông qua shared interrupt port (IRQ_F2P)

## Công cụ
- **Vivado 2022.2** - Thiết kế phần cứng
- **Vitis 2022.2** - Phát triển phần mềm
- **Board:** PYNQ-Z2 (xc7z020clg400-1)

## Cấu trúc thư mục
```
zynq_interrupts/
├── zynq_interrupts.xpr          # Vivado project file
├── zynq_interrupts.srcs/        # Source files & block design
├── sources/
│   └── zynq_interrupts/
│       ├── interrupt_counter_tut_2B.c   # Exercise 2C - Button interrupt
│       └── interrupt_counter_tut_2D.c   # Exercise 2D - Button + Timer interrupt
├── .gitignore
└── README.md
```

## Block Diagram
Hệ thống bao gồm Zynq PS kết nối với 2 AXI GPIO và 1 AXI Timer qua AXI Interconnect. Các nguồn interrupt được ghép nối bằng Concat IP trước khi truyền đến IRQ_F2P của Zynq PS.

## Kết quả
- **Timing:** WNS = 12.431 ns, WHS = 0.062 ns — Đạt tất cả ràng buộc timing
- **Utilization:** Slice LUTs ≈ 1.74%, Slice Registers ≈ 1.00% — Sử dụng tài nguyên hiệu quả

## Tác giả
- Môn: Thiết kế kết hợp HW/SW
- Board: PYNQ-Z2
- Tool: Vivado/Vitis 2022.2
