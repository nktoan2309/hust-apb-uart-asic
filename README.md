# ASIC APB4-UART trên Sky130

## Tổng quan dự án

Dự án triển khai ngoại vi UART song công với giao diện thanh ghi APB4, từ RTL đến layout GDSII sau routing trên Sky130A. Lõi `apb_uart` đưa giao diện APB4 ra trực tiếp để tích hợp và kiểm chứng. Top Tiny Tapeout `tt_um_hust_apb_uart` bổ sung cầu SPI-to-APB để thiết bị chủ truy cập ngoại vi qua một tile 1×1. **GDS #3** là ứng viên cuối của đồ án, triển khai ở **25 MHz**. [Workflow GDS #3](https://github.com/nktoan2309/hust-apb-uart-g7/actions/runs/46039405039)

## Tính năng

- Giao dịch APB4 không có wait state, hỗ trợ ghi theo byte strobe và kiểm tra địa chỉ, quyền truy cập
- Hai đường TX và RX độc lập, mỗi đường có một thanh ghi đệm 1 byte
- Bộ tạo baud phân số với nhịp 16×, hỗ trợ cấu hình số bit dữ liệu, parity và số stop bit
- Điều khiển luồng CTS/RTS, trạng thái TX/RX, cờ lỗi RX và ngắt có thể bật hoặc tắt theo từng nhóm
- Cầu SPI mode 0 để truy cập thanh ghi qua Tiny Tapeout wrapper

## Kiến trúc

Cầu SPI và UART dùng chung một clock domain. Cầu đồng bộ các tín hiệu SPI đầu vào, giải mã khung và phát giao dịch trên bus APB nội bộ. Trong lõi, bộ giải mã APB và khối thanh ghi điều khiển bộ tạo baud, TX datapath và RX datapath. Wrapper đưa các tín hiệu UART, điều khiển luồng, trạng thái và ngắt ra chân của tile. [RTL lõi](rtl/apb_uart.v) · [Cầu SPI](rtl/spi2apb.v) · [Tiny Tapeout wrapper](rtl/tt_um_hust_apb_uart.v)

### Sơ đồ kiến trúc hệ thống

<!-- Vị trí dành cho sơ đồ kiến trúc hệ thống. -->

## Thông số kỹ thuật

| Hạng mục | Cấu hình |
| --- | --- |
| Công nghệ | Sky130A, thư viện standard-cell `sky130_fd_sc_hd` |
| Clock hệ thống | 25 MHz, chu kỳ 40 ns |
| Giao diện lõi | APB4, địa chỉ byte 12 bit, dữ liệu 32 bit và 4 bit write strobe |
| Bản đồ thanh ghi | TXDATA, RXDATA, CFG, CTRL, STAT, BAUD và IER |
| Khung UART | 5–8 bit dữ liệu, 1 hoặc 2 stop bit, tùy chọn không parity, parity chẵn hoặc parity lẻ |
| Các tốc độ bắt buộc | 2.400, 4.800, 9.600, 19.200, 38.400, 57.600 và 115.200 baud |
| SPI trên wrapper | Mode 0, MSB trước, khung 56 bit gồm lệnh, dữ liệu và trạng thái. Testbench chạy SCLK ở 2,5 MHz. |
| Top cho Physical Design | `tt_um_hust_apb_uart` trên tile Tiny Tapeout 1×1 |

[RTL thanh ghi](rtl/apb_regs.v) · [Bộ tạo baud](rtl/baud_gen.v) · [Testbench tích hợp SPI](sim/tb/tb_tt_um_hust_apb_uart.v) · [Cấu hình Physical Design](<G7 Result/GDS_3/runs/wokwi/resolved.json>)

## Cấu trúc repository

| Đường dẫn | Nội dung |
| --- | --- |
| [`rtl/`](rtl/) | RTL có thể tổng hợp của lõi UART, cầu SPI và Tiny Tapeout wrapper |
| [`sim/tb/`](sim/tb/) | Testbench RTL do nhóm viết để kiểm chứng từng khối và hệ thống tích hợp |
| [`sim/testplan.md`](sim/testplan.md) | Kế hoạch kiểm chứng và phương pháp đo coverage |
| [`Diagram/`](Diagram/) | Sơ đồ TX controller và TX datapath có thể chỉnh sửa |
| [`build/`](build/) | Các bằng chứng được lưu từ Synthesis, STA, kiểm tra tương đương, GLS và Sign-off |
| [`G7 Result/`](<G7 Result/>) | Artifact GDS #3 và các báo cáo kiểm chứng vật lý |
| [`PROJECT_REPORT.md`](PROJECT_REPORT.md) | Báo cáo kỹ thuật G1–G9 được lưu nguyên văn |

## Yêu cầu môi trường

- Git để làm việc với repository
- PowerShell để chạy các lệnh bên dưới
- Siemens Questa có giấy phép, với `vlib`, `vmap`, `vlog` và `vsim` trong `PATH`. Lượt mô phỏng RTL tích hợp đã lưu dùng Questa Starter 2025.2.

Lệnh mô phỏng RTL bên dưới dùng mã nguồn thiết kế và testbench tích hợp của nhóm. Quy trình RTL-to-GDSII đã thực hiện sử dụng Yosys, OpenSTA, EQY, LibreLane và PDK Sky130A.

## Chuẩn bị

Mở PowerShell tại thư mục gốc của repository. Kiểm tra đường dẫn đến các công cụ Questa để chắc chắn đang dùng đúng bản cài đặt.

```powershell
Get-Command vlib, vmap, vlog, vsim -ErrorAction Stop | Select-Object Name, Source
```

## Mô phỏng

Chạy testbench tích hợp RTL SPI–APB–UART từ thư mục gốc của repository. Các lệnh lấy đường dẫn tuyệt đối của RTL và testbench trước khi tạo thư viện mô phỏng mới trong thư mục tạm của hệ thống.

```powershell
$rtl = @(Get-ChildItem -LiteralPath 'rtl' -Filter '*.v' -File |
    Sort-Object Name | Select-Object -ExpandProperty FullName)
$tb = (Resolve-Path -LiteralPath 'sim/tb/tb_tt_um_hust_apb_uart.v').Path
$runDir = Join-Path ([IO.Path]::GetTempPath()) ("apb-uart-rtl-" + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $runDir | Out-Null

Push-Location -LiteralPath $runDir
try {
    vmap -c
    if ($LASTEXITCODE -ne 0) { throw 'Could not initialize the Questa library map.' }

    vlib work
    if ($LASTEXITCODE -ne 0) { throw 'Could not create the work library.' }

    vmap work work
    if ($LASTEXITCODE -ne 0) { throw 'Could not map the work library.' }

    vlog -sv -work work @rtl $tb
    if ($LASTEXITCODE -ne 0) { throw 'RTL compilation failed.' }

    vsim -c work.tb_tt_um_hust_apb_uart -l simulation.log -do 'onfinish stop; run -all; quit -f'
    if ($LASTEXITCODE -ne 0 -or
        -not (Select-String -LiteralPath 'simulation.log' -SimpleMatch 'PASS: tb_tt_um_hust_apb_uart (56 checks)' -Quiet)) {
        throw "Wrapper test failed. See $runDir/simulation.log"
    }
    Write-Output "PASS. Transcript saved to $runDir/simulation.log"
} finally {
    Pop-Location
}
```

Testbench kiểm tra reset, đọc và ghi thanh ghi qua SPI, xử lý lệnh không hợp lệ, phát UART theo CTS, dữ liệu nhận và các cờ RX. [Testbench tích hợp](sim/tb/tb_tt_um_hust_apb_uart.v) · [Transcript mô phỏng RTL](build/sim/wrapper/tb_tt_um_hust_apb_uart.transcript)

## Quy trình RTL-to-GDSII

1. **Thiết kế và kiểm chứng RTL.** Phát triển và kiểm chứng lõi APB4, sau đó chạy testbench tích hợp cho SPI wrapper. [Kế hoạch kiểm chứng](sim/testplan.md)
2. **Synthesis và kiểm tra tương đương.** G4 dùng netlist lõi do Yosys tổng hợp. G6 dùng netlist wrapper ánh xạ sang Sky130 để chạy STA trước routing và kiểm tra tương đương bằng EQY. [Netlist G4](build/sim/netlist/apb_uart_netlist.v) · [Báo cáo G6](build/sta/summary.md)
3. **Physical Design.** Workflow Tiny Tapeout thực hiện Synthesis, Floorplanning, Placement, Clock Tree Synthesis (CTS), Routing, Timing Repair và trích xuất ký sinh cho wrapper. [Workflow GDS #3](https://github.com/nktoan2309/hust-apb-uart-g7/actions/runs/46039405039) · [GDS sau routing](<G7 Result/GDS_3/runs/wokwi/final/gds/tt_um_hust_apb_uart.gds>)
4. **Kiểm chứng sau routing.** Lượt `core_min0` cung cấp netlist và SDF để chạy hồi quy APB trên lõi. GDS #3 cung cấp artifact cho Gate-Level Simulation (GLS) của wrapper, STA sau routing, thí nghiệm E8 và Physical Sign-off. [Tổng hợp GLS lõi](build/sim/gls-core/summary_min0.csv) · [Chẩn đoán GLS wrapper tại FF](build/sim/gls-wrapper/diagnostic-ff/ff-transcript.log) · [E8](build/sta/e8-sensitivity/summary.md) · [Sign-off G9](<G7 Result/summary.md#g9--physical-sign-off>)

## Xem layout ASIC (2D / 3D)

Hai viewer tải cùng bản OASIS của `tt_um_hust_apb_uart` trên Sky130A. Bản này được xuất bản từ commit `f2e74e0`. [Job viewer của GDS #3](https://github.com/nktoan2309/hust-apb-uart-g7/actions/runs/46039405039/job/140645194110)

- [2D tương tác trên Tiny Tapeout Explorer](https://gds-explorer.tinytapeout.com/viewer?file=https%3A%2F%2Fnktoan2309.github.io%2Fhust-apb-uart-g7%2Ftinytapeout.oas&pdk=sky130A) · [Ảnh 2D trên GitHub Pages](https://nktoan2309.github.io/hust-apb-uart-g7/gds_render.png)
- [Mô hình 3D trên Tiny Tapeout GDS Viewer](https://gds-viewer.tinytapeout.com/?model=https%3A%2F%2Fnktoan2309.github.io%2Fhust-apb-uart-g7%2Ftinytapeout.oas&pdk=sky130A)
- File GDSII chính thức có cùng SHA-256 ở cả hai địa chỉ. [GDSII trong repository](<G7 Result/GDS_3/runs/wokwi/final/gds/tt_um_hust_apb_uart.gds>) · [Tải GDSII từ GitHub Pages](https://nktoan2309.github.io/hust-apb-uart-g7/tinytapeout.gds)

![Ảnh render layout của APB4-UART Tiny Tapeout wrapper từ GDS #3](<G7 Result/GDS_3/runs/wokwi/final/render/tt_um_hust_apb_uart.png>)

## Kết quả

<a id="chỉ-mục-báo-cáo-g1g9"></a>
<a id="provenance-g3g4"></a>
<a id="setuphold-slew-và-fanout-sau-route"></a>
<a id="g8--mô-phỏng-gate-level-với-sdf"></a>
<a id="bằng-chứng-và-phạm-vi-annotation"></a>

| Mốc | Phạm vi và kết quả |
| --- | --- |
| G1–G2 | Lõi triển khai bản đồ thanh ghi, bộ tạo baud phân số và các UART datapath. Lõi đạt kiểm tra lint và latch. CI của wrapper ghi nhận ba cảnh báo đầu vào không sử dụng và 0 lỗi lint. [Báo cáo dự án](PROJECT_REPORT.md#chỉ-mục-báo-cáo-g1g9) |
| G3 | RTL trước tích hợp wrapper đạt **128/128** ca. Sau tích hợp, lõi đạt **20/20 ca công khai và 8/8 ca do nhóm viết**. Suite kết hợp đạt **98,55% statement coverage, 98,05% branch coverage và 100% coverage trên các trạng thái FSM do công cụ nhận diện**. [Provenance](PROJECT_REPORT.md#provenance-g3g4) · [Tổng hợp coverage](build/sim/doi/coverage_rtl_totals.csv) |
| G4 | **20/20** ca công khai đạt trên netlist tổng hợp của `apb_uart` đã xác minh SHA-256. [Kết quả G4](build/sim/netlist/tests/summary.csv) |
| G5 | DFT là mốc tùy chọn, ngoài phạm vi triển khai của đồ án. |
| G6 | EQY xác nhận tương đương giữa RTL wrapper và netlist B6 đã ánh xạ. Hold slack xấu nhất trước routing ở FF là **−0,0207 ns**. [Báo cáo STA và EQY](build/sta/summary.md) |
| G7 | GDS #3 đạt yêu cầu Setup/Hold sau routing ở 25 MHz. Worst setup slack **+19,2976 ns**, worst hold slack **+0,1178 ns** và TNS của cả hai bằng 0. [Metrics sau routing](<G7 Result/GDS_3/runs/wokwi/final/metrics.json>) |
| G8 | Netlist `core_min0` của lõi `apb_uart` đạt **60/60** lượt mô phỏng công khai có SDF trên TT, SS và FF. Wrapper GDS #3 đạt **56 phép kiểm tích hợp ở mỗi corner**. Lượt chẩn đoán riêng tại FF cũng đạt **56/56**, dùng netlist và SDF của bản GDS #3 đã chốt. [Kết quả của lõi](build/sim/gls-core/summary_min0.csv) · [Chi tiết GLS](PROJECT_REPORT.md#g8--mô-phỏng-gate-level-với-sdf) |
| G9 | GDS #3 đạt **5/5 tiêu chí Sign-off của đồ án**. Magic DRC và lượt KLayout DRC độc lập ghi 0 vi phạm, LVS khớp, antenna có 0 vi phạm và cả bốn job trong workflow Tiny Tapeout đều thành công. [Báo cáo Sign-off](<G7 Result/summary.md#g9--physical-sign-off>) |

Thí nghiệm E8 đo ảnh hưởng của việc tăng setup uncertainty và output load trên cùng một wrapper sau routing. STA baseline ghi nhận **105 điểm vượt giới hạn max-slew tại corner xấu nhất** và **16 điểm vượt giới hạn max-fanout ở mỗi corner** theo SDC của thiết kế. Các số liệu này thuộc nhóm kiểm tra ràng buộc điện, có phạm vi riêng so với Setup/Hold và DRC vật lý. [Thí nghiệm E8](build/sta/e8-sensitivity/summary.md) · [Phạm vi STA và kiểm tra ràng buộc](PROJECT_REPORT.md#setuphold-slew-và-fanout-sau-route)

## Tài liệu

- [Báo cáo kỹ thuật G1–G9](PROJECT_REPORT.md)
- [Báo cáo tổng kết đồ án (Word)](Bao_cao_tong_ket_ASIC_APB4_UART_G1-G9.docx)
- [Kế hoạch kiểm chứng](sim/testplan.md)
- [Phân tích độ nhạy timing E8](build/sta/e8-sensitivity/summary.md)
- [Layout GDS #3 và bằng chứng Sign-off](<G7 Result/summary.md#g9--physical-sign-off>) · [Workflow GDS #3](https://github.com/nktoan2309/hust-apb-uart-g7/actions/runs/46039405039)

`PROJECT_REPORT.md` giữ nguyên các tham chiếu tới workspace gốc. Một số liên kết cần truy cập tài liệu học phần, bộ test giới hạn quyền truy cập, PDK cục bộ hoặc dữ liệu do trình mô phỏng sinh ra. Lệnh G6 trong báo cáo phụ thuộc vào các tệp cục bộ này. Ví dụ mô phỏng RTL ở trên dùng mã nguồn và testbench của repository.

## Giới hạn

- Kết quả hồi quy đầy đủ bộ hidden tests thuộc revision trước tích hợp wrapper. Bằng chứng sau tích hợp gồm bộ ca công khai, bộ ca do nhóm viết và testbench tích hợp riêng.
- Kết quả STA và GLS áp dụng cho clock, I/O delay, tải, timing model và process corner đã ghi trong báo cáo. Timing trên board và các thông số đo trên silicon chưa được xác minh.
- GDS #3 là ứng viên cuối của đồ án. Việc đánh giá điều kiện tapeout và bring-up trên board cần bằng chứng riêng.
