# APB UART

Thiết kế UART có giao diện thanh ghi APB, bộ tạo tick dùng bộ chia nguyên và phần lẻ, cùng hai đường phát và nhận. Top-level của project Quartus là `apb_uart`. Wrapper Tiny Tapeout `tt_um_hust_apb_uart` nối `spi2apb` với lõi `apb_uart`.

## Cấu trúc dự án

| Đường dẫn | Nội dung |
| --- | --- |
| [`rtl/`](rtl/) | RTL của APB, bộ tạo baud, UART TX/RX và cầu SPI–APB |
| [`sim/tb/`](sim/tb/) | Testbench các khối RTL và testbench tích hợp `tb_tt_um_hust_apb_uart` |
| [`sim/testplan.md`](sim/testplan.md) | Bảng yêu cầu, suite kiểm chứng `doi` và cách đo độ phủ mã |
| [`Diagram/APB_UART.drawio`](Diagram/APB_UART.drawio) | File Draw.io chung cho các sơ đồ thiết kế |
| [`apb_uart.qpf`](apb_uart.qpf), [`apb_uart.qsf`](apb_uart.qsf) | Project và cấu hình Quartus |
| [`modelsim.ini`](modelsim.ini) | Cấu hình QuestaSim và ánh xạ thư viện `work` |
| [`sim/public-tests/sta/`](sim/public-tests/sta/) | Script tổng hợp và phân tích timing của thầy cho wrapper Tiny Tapeout |

Kết quả chạy nằm trong `build/`.

| Đường dẫn | Kết quả |
| --- | --- |
| `build/quartus/` | Báo cáo và file lập trình `.sof`. Netlist mô phỏng Quartus nằm trong `simulation/questa/` bên trong thư mục này. |
| `build/sim/` | Mô phỏng chức năng và coverage. Netlist Yosys cùng kết quả test nằm trong `netlist/`. |
| `build/sta/` | Netlist ánh xạ Sky130, báo cáo setup/hold, kết quả EQY và PDK dùng để chạy lại |

Trong `build/sim/`, `public-tests/` chứa kết quả 20 test công khai và 108 test ẩn trên RTL trước khi tích hợp wrapper. `doi/` chứa kết quả kiểm chứng và độ phủ của suite chạy sau tích hợp, `wrapper/` chứa mô phỏng tích hợp SPI–APB–UART, và `coverage/` chứa báo cáo độ phủ của các testbench riêng.

Quartus quản lý `db/`, `incremental_db/` và `apb_uart.qws` cạnh project. Kết quả đã lưu trong `build/` thuộc các lần chạy trước. Chạy lại công cụ nếu cần kết quả từ RTL hiện tại.

## Mô phỏng RTL bằng QuestaSim

Mở PowerShell tại thư mục gốc dự án và bảo đảm `vlib`, `vlog`, `vsim` có trong `PATH`.

```powershell
New-Item -ItemType Directory -Force -Path build/sim | Out-Null
if (-not (Test-Path -LiteralPath build/sim/work)) {
    vlib build/sim/work
}
$rtlAndTests = @(Get-ChildItem -LiteralPath rtl,sim/tb -Filter *.v -File | ForEach-Object FullName)
vlog -sv -work work @rtlAndTests
vsim -c work.tb_apb_uart -l build/sim/tb_apb_uart.transcript -wlf build/sim/tb_apb_uart.wlf -do 'run -all; quit -f'
```

Kết quả thành công có dòng `PASS: tb_apb_uart`. Sau khi biên dịch, có thể kiểm tra tích hợp SPI–APB–UART và cập nhật kết quả của wrapper bằng lệnh sau.

```powershell
New-Item -ItemType Directory -Force -Path build/sim/wrapper | Out-Null
vsim -c work.tb_tt_um_hust_apb_uart -l build/sim/wrapper/tb_tt_um_hust_apb_uart.transcript -wlf build/sim/wrapper/tb_tt_um_hust_apb_uart.wlf -do 'run -all; quit -f'
```

Chạy lại cùng bộ test, mã test và seed để cập nhật các file kết quả tại cùng đường dẫn. `make regress` ghi đè `summary.csv`. Thư viện mô phỏng tạm tự được dọn khi từng ca kết thúc. [Lệnh chạy bộ test](sim/public-tests/README.md#2-chạy-bằng-questasim)

## Biên dịch FPGA bằng Quartus

Mở `apb_uart.qpf` và chọn **Processing → Start Compilation**. Có thể chạy từ thư mục gốc bằng lệnh sau nếu `quartus_sh` có trong `PATH`.

```powershell
quartus_sh --flow compile apb_uart
```

Báo cáo và file lập trình đi vào `build/quartus/`. Cấu hình EDA Netlist Writer dùng `build/quartus/simulation/questa/` cho netlist mô phỏng. [Tài liệu cấu hình EDA của Altera](https://docs.altera.com/r/docs/683296/25.3/quartus-prime-pro-edition-settings-file-reference-manual/eda_netlist_writer_output_dir?contentId=95lvaHWgzSf3noci2f2tkA)

## Chỉ mục báo cáo G1–G9

Ứng viên cuối là GDS #3 của `tt_um_hust_apb_uart` tại commit `f2e74e09bb46206bf9bad79ada6c67a958d494e8`, clock 25 MHz. [Định danh artifact](<G7 Result/GDS_3/runs/wokwi/final/commit_id.json>) · [GDS đã chốt](<G7 Result/GDS_3/runs/wokwi/final/gds/tt_um_hust_apb_uart.gds>) · [Workflow GDS #3](https://github.com/nktoan2309/hust-apb-uart-g7/actions/runs/46039405039)

| Mốc | Trạng thái và bằng chứng chính |
| --- | --- |
| G1 — Đặc tả và kiến trúc | **Còn hoàn thiện tài liệu.** Đã có RTL, testplan và sơ đồ TX. Cần hoàn thiện sơ đồ tổng thể, thuyết minh datapath và đưa bảng thanh ghi, bảng BAUD ở 25 MHz vào báo cáo. [Checklist của thầy](taiLieu/HD-APB-UART-tuong-tac.html#kiem-tra) · [Sơ đồ](Diagram/APB_UART.drawio) · [Testplan](sim/testplan.md) |
| G2 — RTL, lint và latch | **Lõi `apb_uart` đạt** lint và kiểm tra latch. CI của wrapper báo ba cảnh báo `UNUSEDSIGNAL`. [Lint lõi](build/lint/verilator.log) · [Kiểm tra latch](build/lint/yosys_proc.log) · [Lint wrapper](<G7 Result/summary.md#ba-cảnh-báo-lint>) |
| G3 — Kiểm chứng RTL | **Đạt tiêu chí public và độ phủ.** Suite `doi` trên RTL sau tích hợp đạt 20/20 public và 8/8 ca đội. Phạm vi của bộ 128 ca được ghi ở phần provenance bên dưới. [Kết quả `doi`](build/sim/doi/summary.csv) · [Độ phủ RTL](build/sim/doi/coverage_rtl_totals.csv) |
| G4 — Netlist Yosys | **20/20 public PASS** trên netlist lõi `apb_uart` đã xác minh SHA-256. [Netlist](build/sim/netlist/apb_uart_netlist.v) · [Kết quả G4](build/sim/netlist/tests/summary.csv) |
| G5 — DFT | **Ngoài phạm vi triển khai.** Tài liệu ghi đây là phần cộng điểm. [Lịch và các mốc](taiLieu/HD-APB-UART-tuong-tac.html#tong-quan) |
| G6 — STA và tương đương logic | **Đã có STA trước route và EQY PASS** cho netlist Sky130 của wrapper. Hold xấu nhất trước route là −0,0207 ns tại FF. [Báo cáo G6](build/sta/summary.md) |
| G7 — Layout Tiny Tapeout 1×1 | **Đạt setup/hold sau route.** Worst setup +19,2976 ns và worst hold +0,1178 ns. Các điểm vượt giới hạn slew/fanout của SDC được ghi riêng bên dưới. [Báo cáo G7](<G7 Result/summary.md>) |
| G8 — GLS có SDF | **Đạt.** Lõi `apb_uart` đạt 60/60 public trên TT, SS, FF. Wrapper từ GDS #3 có bằng chứng GLS tích hợp riêng. [Kết quả lõi](build/sim/gls-core/summary_min0.csv) · [Chẩn đoán FF của wrapper](build/sim/gls-wrapper/diagnostic-ff/ff-transcript.log) |
| G9 — Physical Sign-off | **Đạt 5/5** tiêu chí trên GDS #3. [Bảng sign-off và nguồn bằng chứng](<G7 Result/summary.md#g9--physical-sign-off>) |

**Phần E của báo cáo.** E4 (testplan), E5 (bảng kết quả mô phỏng), E7 (phân tích đường găng) và E8 (độ nhạy ràng buộc) có yêu cầu được xác nhận trong các hướng dẫn hiện có. E8 đã hoàn thành. Cần đối chiếu `03-tieu-chi-cham.md` để chốt bảng E1–E10, đặc biệt là E1–E3, E6, E9 và E10. [Hướng dẫn testplan và kết quả mô phỏng](taiLieu/HD-testplan-testbench.html) · [Hướng dẫn STA](taiLieu/HD-STA.html) · [Hồ sơ E8](build/sta/e8-sensitivity/summary.md)

### Provenance G3/G4

- **G3 trước tích hợp wrapper.** Lượt Questa Starter 2025.2 ngày 27/11/2026, seed 1, đạt **128/128** gồm 20 public và 108 hidden. Lượt chạy lấy SHA-256 của các nguồn RTL trước `vlog`, kiểm tra lại sau compile và sau hồi quy. Audit đối chiếu đủ 128 log với danh sách test và CSV. Kết quả hidden áp dụng cho revision trước tích hợp wrapper. CSV bộ H trên RTL cuối là bằng chứng còn thiếu theo Bước 8 của hướng dẫn testbench. [Manifest RTL](build/sim/public-tests/rtl_sha256.csv) · [20 public](build/sim/public-tests/public/summary.csv) · [108 hidden](build/sim/public-tests/hidden/summary.csv) · [Hướng dẫn bộ H](taiLieu/HD-testplan-testbench.html#b8)
- **G3 sau tích hợp wrapper.** Lượt `doi` ngày 27/11/2026, seed 1, biên dịch `rtl/*.v` với `files.f` sau khi đưa các cờ trạng thái ra wrapper. Lượt này đạt **20/20 public và 8/8 test đội**. Audit đối chiếu đủ 20 log public và 20 UCDB, với số checks từng ca khớp lượt public gốc. Độ phủ RTL trên toàn suite `doi` là **98,55% statement**, **98,05% branch** và **100% FSM state**. Liên kết với revision sau tích hợp dựa trên trình tự compile, log và các vị trí dòng trong báo cáo coverage. Lượt này thiếu manifest SHA-256 riêng tại thời điểm compile. [Transcript đại diện](build/sim/doi/P1.1.transcript) · [Kết quả](build/sim/doi/summary.csv) · [Coverage chi tiết](build/sim/doi/coverage_details_final.txt) · [Tổng hợp coverage](build/sim/doi/coverage_rtl_totals.csv)

Trong 11 file có hash ở cả hai snapshot, chỉ `apb_regs.v` và `apb_uart.v` khác. Audit đối chiếu bản trước tích hợp với SHA-256 G3 và xác nhận toàn bộ thay đổi chức năng nằm ở việc đưa ba cờ đã có ra cổng. `apb_regs` đổi khai báo `rx_done` và `parity_err` từ `reg` nội bộ thành `output reg`. `apb_uart` đưa `tx_done` từ wire nội bộ ra cổng và nối hai cổng mới từ `apb_regs`. Logic cập nhật cờ và giao diện APB/UART gốc giữ nguyên. Hai cột SHA-256 bên dưới tính trên byte gốc tương ứng. Artifact GDS #3 dùng LF và khớp nội dung RTL cuối trong workspace sau khi chuẩn hóa CRLF/LF. [Manifest G3](build/sim/public-tests/rtl_sha256.csv) · [Manifest RTL cuối trong workspace](build/sta/rtl_sha256.csv) · [Testbench wrapper kiểm các cờ](sim/tb/tb_tt_um_hust_apb_uart.v)

| RTL | SHA-256 trước tích hợp (G3) | SHA-256 nguồn trong GDS #3 |
| --- | --- | --- |
| [`apb_regs.v`](<G7 Result/GDS_3/src/apb_regs.v>) | `E6133F5798FB98AE2D4453DDAFF1C310AF72E41ABAC1305364D41C38E1C34C8F` | `E0F4CBD18C9D1834C858C11B03F93833418D3DC355EF0D11E8BE0590C7FCF8E3` |
| [`apb_uart.v`](<G7 Result/GDS_3/src/apb_uart.v>) | `824B22288533951B811FEEED58C55A636786D9379306848E5B3C6F8C2090C131` | `CD78D7F16C60D73F2BD1CBA9701403CB257EE044BCD4DD20A8CB7DAB2920749D` |

**G4.** Lượt 20/20 PASS biên dịch `files.f` cùng netlist Yosys gốc `build/sim/netlist/g4/apb_uart_netlist.v` bằng `vlog -sv -mfcu`. Netlist và thư mục kết quả của lượt 11:21 ngày 27/11/2026 sau đó được chuyển vào `build/sim/netlist/` và `build/sim/netlist/tests/`. Khi tái tạo netlist từ RTL sau tích hợp bằng Yosys 0.52, SHA-256 trước và sau lần tái tạo trùng nhau và khớp file hiện còn. Giá trị đã xác minh là `453D7865A5F7D24A3064B0024CFA9B77BAE9D3D6553889249F7A750978A50B23`. [Netlist](build/sim/netlist/apb_uart_netlist.v) · [Lệnh tổng hợp](build/sim/netlist/synth.ys) · [Log Yosys](build/sim/netlist/yosys.log) · [Log P1.1](build/sim/netlist/tests/P1.1.log) · [Kết quả 20 ca](build/sim/netlist/tests/summary.csv)

### Setup/hold, slew và fanout sau route

STA của GDS #3 đạt setup/hold theo SDC 40 ns, với setup TNS và hold TNS đều bằng 0. Audit DRV ghi **105 điểm vượt max-slew ở corner xấu nhất `max_ss`** và **16 điểm vượt max-fanout ở từng corner**, theo ngưỡng SDC **0,75 ns** và **10 tải**. Số vi phạm max-capacitance là **0**. Đây là các kết quả kiểm tra theo ràng buộc thiết kế. Audit chưa phát hiện vi phạm giới hạn Liberty trong phạm vi đã đối chiếu. Kết quả DRC vật lý nằm trong hồ sơ G9. [SDC sau route](<G7 Result/GDS_3/runs/wokwi/final/sdc/tt_um_hust_apb_uart.sdc>) · [Metrics theo corner](<G7 Result/GDS_3/runs/wokwi/final/metrics.json>) · [Chi tiết max_ss](<G7 Result/GDS_3/runs/wokwi/55-openroad-stapostpnr/max_ss_100C_1v60/checks.rpt>)

Trong E8, tăng setup uncertainty lên 1,00 ns làm worst setup slack giảm 0,75 ns và giữ nguyên worst hold slack. Tăng tải đầu ra lên 0,1000 pF giữ nguyên hai giá trị worst slack toàn thiết kế, nhưng làm chậm các đường ra và tăng số điểm vượt slew tại `max_ss` từ 105 lên 119. Kết quả này áp dụng cho tải thử nghiệm. Baseline GDS #3 vẫn dùng tải của SDC gốc. [Bảng kết quả, lệnh và hash của E8](build/sta/e8-sensitivity/summary.md)

### Cấu hình STA G6

G6 dùng [`tt_wrapper.sdc`](sim/public-tests/sta/tt_wrapper.sdc) với `clk` 40 ns và thư viện Sky130A ở các corner `tt`, `ss`, `ff`.

### Tự chạy lại G6 bằng Docker

Mở Docker Desktop, rồi chạy trong PowerShell từ thư mục gốc dự án.

```powershell
.\sim\run_g6.ps1
```

[Script chạy G6](sim/run_g6.ps1) dùng hai image cục bộ `cuoi-ki-tks-g6:2.7.0` và `cuoi-ki-tks-g6-formal:0.52`. Giữ `pdk/` và `wrapper_final.eqy` trong `build/sta/` để dùng lại. Mỗi lượt chạy cập nhật netlist, báo cáo timing và log EQY tại cùng đường dẫn trong `build/sta/`.

| Bước | Lệnh và kết quả trong `build/sta/` |
| --- | --- |
| Tổng hợp | `make all` gọi Yosys để ánh xạ RTL trong `rtl/` sang `teacher_sta/out/tt_um_hust_apb_uart.v`. |
| STA | Cùng lệnh `make all` gọi OpenSTA cho `tt`, `ss`, `ff`. Đọc `setup_ws` và `hold_ws` trong `teacher_sta/out/<corner>/summary.txt`. Slack âm báo vi phạm timing. `setup.rpt` và `hold.rpt` cho biết các đường cụ thể. |
| LEC | `eqy -j 6` lấy cấu hình từ `wrapper_final.eqy` và so sánh RTL với netlist vừa tạo. Tìm `DONE (PASS, rc=0)` trong `eqy.log` hoặc kiểm tra file `eqy/PASS`. File trung gian nằm trong container. |

Hold slack xấu nhất chuyển từ −0,0207 ns trước đặt và đi dây ở G6 lên +0,1178 ns sau route ở G7. Báo cáo G7 ghi kết quả theo corner và bằng chứng sign-off G9. [Báo cáo G6](build/sta/summary.md) · [Báo cáo G7](<G7 Result/summary.md>)

### G8 — Mô phỏng gate-level với SDF

**G8 đạt tiêu chí 20 ca công khai có SDF ở cả TT, SS và FF trên lõi `apb_uart`.** Lượt `core_min0` ngày 30/11/2026 đạt 60/60 lượt mô phỏng. Wrapper `tt_um_hust_apb_uart` có bằng chứng tích hợp SPI–APB–UART riêng từ artifact GDS #3, đạt 56 checks ở mỗi corner. [Checklist của thầy](taiLieu/HD-APB-UART-tuong-tac.html) · [CSV G8](build/sim/gls-core/summary_min0.csv) · [Log wrapper](build/sim/gls-wrapper/)

#### Công cụ và quy trình

1. Chạy LibreLane 3.0.14 bằng Docker Desktop với Sky130A, Open PDKs `8afc8346a57fe1ab7934ba5a6056ea8b43078e71` và `sky130_fd_sc_hd`. Top triển khai là `apb_uart`, `pclk` 25 MHz, chu kỳ 40 ns, clock uncertainty 0,25 ns. `FP_CORE_UTIL = 35` và `PL_TARGET_DENSITY_PCT = 55`. [Cấu hình cũ](build/sim/gls-core/config.json) · [Cấu hình mới](build/sim/gls-core/config_min0.json) · [Phiên bản PDK](build/sim/gls-core/pdk/sky130A/.config/nodeinfo.json)
2. Chạy `core_min0` đến `OpenROAD.STAPostPNR`. `PNR_SDC_FILE` và `SIGNOFF_SDC_FILE` cùng trỏ đến `apb_uart_min0.sdc`. SDC xuất ra sau PnR giữ `-min 0 ns` và `-max 8 ns` cho 51 bit đầu vào APB gồm `psel`, `penable`, `pwrite`, `paddr`, `pstrb`, `pwdata`. `rx`, `cts_n` và `presetn` giữ 8 ns. [SDC đầu vào](build/sim/gls-core/apb_uart_min0.sdc) · [SDC sau PnR](build/sim/gls-core/runs/core_min0/final/sdc/apb_uart.sdc) · [Log triển khai](build/sim/gls-core/runs/core_min0/flow.log)
3. Biên dịch model timing Sky130, gate-level netlist `apb_uart.nl.v` và `files.f` vào `work_min0` với Questa Starter 2025.2. Top mô phỏng là `tb_top` nguyên bản của thầy. Gắn SDF tại `/tb_top/dut`, chạy danh sách public với `+SEED=1` và độ phân giải 1 ps. Metadata Questa xác nhận cả nguồn biên dịch và đường dẫn SDF thuộc `core_min0`. [Filelist](sim/public-tests/files.f) · [Testbench](sim/public-tests/tb/tb_top.sv) · [Danh sách test](sim/public-tests/suites/public.txt) · [Ánh xạ thư viện](build/sim/gls-core/modelsim.ini#L75) · [Metadata biên dịch](build/sim/gls-core/work_min0/_info#L107)

#### Kết quả GLS và STA

| Corner dùng trong GLS | Tùy chọn Questa | `core` PASS | `core_min0` PASS | Setup WS mới (ns) | Hold WS mới (ns) | Log mới |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| TT `nom_tt_025C_1v80` | `-sdftyp` | 3/20 | 20/20 | +18,9028 | +0,2723 | [TT](build/sim/gls-core/min0_tt/) |
| SS `max_ss_100C_1v60` | `-sdfmax` | 20/20 | 20/20 | +13,3531 | +0,8694 | [SS](build/sim/gls-core/min0_ss/) |
| FF `min_ff_n40C_1v95` | `-sdfmin` | 2/20 | 20/20 | +20,7930 | +0,0908 | [FF](build/sim/gls-core/min0_ff/) |
| **Tổng GLS và worst slack trên cả 9 corner STA** | | **25/60** | **60/60** | **+13,3531** | **+0,0826** | [Metrics STA](build/sim/gls-core/runs/core_min0/final/metrics.json) |

Trong 60 log mới, mỗi corner có đủ 20 mã test phân biệt, 565.703 checks, `errors=0` và thông báo gắn SDF thành công ở mỗi ca. CSV ghi `SDF_OK=True` và `TimingMessages=0` cho cả 60 lượt, khớp đối chiếu log. Điều kiện chấm còn kiểm tra exit code và `sim.status=0` theo mô tả lượt chạy. CSV chỉ lưu kết luận tổng hợp và `sim.status` bị ghi đè qua các ca, nên hai giá trị trung gian này không có lịch sử riêng cho từng ca. Các log có đầy đủ lệnh `vsim` để truy vết corner, test, thư viện và SDF. [CSV cũ](build/sim/gls-core/summary.csv) · [CSV mới](build/sim/gls-core/summary_min0.csv)

STA của `core_min0` có TNS setup/hold bằng 0 và 0 vi phạm setup/hold. Setup xấu nhất là `pstrb[0] → pslverr` tại `max_ss` với input delay 8 ns. Hold xấu nhất là `pwdata[4] → _1017_/D` tại `max_ff` với input delay 0 ns. Lượt `core` cho setup/hold xấu nhất lần lượt +13,9517 ns và +0,1085 ns dưới giả thiết input min = max = 8 ns. [Đường setup](build/sim/gls-core/runs/core_min0/55-openroad-stapostpnr/max_ss_100C_1v60/max.rpt#L7) · [Đường hold](build/sim/gls-core/runs/core_min0/55-openroad-stapostpnr/max_ff_n40C_1v95/min.rpt#L7) · [Metrics cũ](build/sim/gls-core/runs/core/final/metrics.json)

Ở `P2.1`, clocking block `output #0` đổi `pwdata[15]` ngay tại sườn 380 ns khi chuyển từ ghi BAUD sang ghi IER. Trong `core`, đầu vào `D` của `_1043_` đổi trước clock nội 3 ps ở TT và 30 ps ở FF, vi phạm setup và làm `div_frac[3]` thành `X`. Với `-min 0`, hold repair tính đến dữ liệu có thể đến ngay tại sườn clock. Bước post-CTS chèn 77 buffer sửa hold trong `core_min0`, so với 43 ở `core`. Netlist mới có `hold133`, `hold134`, `hold135` trên đường tới `_1043_/D`. Waveform chẩn đoán dùng artifact mới cho thấy `D` đổi **sau** clock nội 1.644 ps ở TT và 1.052 ps ở FF, `Q` giữ `1` và `P2.1` đạt 66 checks ở cả ba corner. Netlist ở bước tổng hợp Yosys của hai lượt trùng SHA-256. [Clocking block](sim/public-tests/tb/apb_if.sv#L24) · [Hold repair cũ](build/sim/gls-core/runs/core/37-openroad-resizertimingpostcts/openroad-resizertimingpostcts.log#L37) · [Hold repair mới](build/sim/gls-core/runs/core_min0/37-openroad-resizertimingpostcts/openroad-resizertimingpostcts.log#L26) · [Buffer trong netlist](build/sim/gls-core/runs/core_min0/final/nl/apb_uart.nl.v#L7123) · [LibreLane timing closure](https://librelane.readthedocs.io/en/stable/usage/timing_closure/index.html)

#### Bằng chứng và phạm vi annotation

Netlist cuối của `core_min0` khác netlist cuối của `core` và trùng SHA-256 với đầu ra bước fill insertion của `core_min0`. Ba SDF cuối trùng SHA-256 với đầu ra `STAPostPNR` tương ứng. Các giá trị dưới đây ghi nhận bộ artifact đã kiểm tra.

| Artifact | SHA-256 |
| --- | --- |
| [Netlist `apb_uart.nl.v`](build/sim/gls-core/runs/core_min0/final/nl/apb_uart.nl.v) | `17af578b3ebf8538c381dc6113b806433bcdb54fd808aac5d33fb8836ca92892` |
| [SDF TT](build/sim/gls-core/runs/core_min0/final/sdf/nom_tt_025C_1v80/apb_uart__nom_tt_025C_1v80.sdf) | `6a03a61503356b0a11ae171dcb8683f756fae366f7be46566a3c5453967b0104` |
| [SDF SS](build/sim/gls-core/runs/core_min0/final/sdf/max_ss_100C_1v60/apb_uart__max_ss_100C_1v60.sdf) | `40b1488c3ad374078ac46c393a60929a613d11b20d56667e7bb3f3240c133fea` |
| [SDF FF](build/sim/gls-core/runs/core_min0/final/sdf/min_ff_n40C_1v95/apb_uart__min_ff_n40C_1v95.sdf) | `f3f059f122430b2a9820a829e7ec1d2a5102d9b597e6b119a4a09e1944d3aafa` |

| Thông báo | Phạm vi đã xác minh |
| --- | --- |
| `SDF-16107` | 17 cảnh báo mỗi log, ở các đường tie-cell có delay 0 đến `prdata[31:16]` và `pready`. Questa chuyển sang gắn tại cổng đích. Các kiểm tra APB vẫn PASS. |
| `SDF-3438` | 23 cảnh báo mỗi log TT/SS và 11 ở FF. Questa cộng delay `INTERCONNECT` vào driver của cổng ra. Đây là cách Questa biểu diễn các đường output-to-output. |
| `vsim-16066` | Có ở tất cả log FF. SDF FF có bốn cạnh xuống `IOPATH` âm ở `_0584_`, `_0618_`, `_0670_`, `_0822_`, lần lượt −2, −17, −18, −24 ps. Chạy chẩn đoán `-negverbose` ghi bốn lần Questa đưa delay âm về 0. Kết quả FF áp dụng cho cách mô phỏng đó. |
| `IATE:01` | Chẩn đoán `P2.1` với `-sdfreport` xác nhận 1.080 timing checks được gắn ở mỗi corner. Báo cáo liệt kê 106 instance có cạnh `RESET_B → Q` gắn một phần và không liệt kê timing check bỏ gắn (`UATC`). |
| `Suppressed Errors: 530` | Không xuất hiện trong 60 log hồi quy dùng thiết kế đã tối ưu. Có trong log `P2.1` tối ưu mới và tái hiện khi biên dịch, tối ưu, mô phỏng trong thư viện tạm. Các log không ghi mã cho 530 thông báo này. Đây là giới hạn của bằng chứng annotation hiện có. |

Các lần chạy dùng `-nocvg`, nên cảnh báo `vsim-3394` liên quan đến thu thập covergroup. Timing checks vẫn bật trong GLS. Có thể tạo lại báo cáo annotation trên artifact đã lưu bằng cách thêm `-sdfreport=<file>` và `+sdf_verbose` vào lượt Questa đại diện cho từng corner. [Log chẩn đoán TT đã lưu](build/sim/gls-core/debug_min0_tt.log) · [Log FF](build/sim/gls-core/min0_ff/P2.1.log) · [Questa SIM Command Reference](https://ww1.microchip.com/downloads/aemDocuments/documents/FPGA/swdocs/questasim/questa_sim_ref_2024_2.pdf)

#### Bàn giao sang G9

Có thể đánh dấu mục GLS có SDF ở TT/SS/FF trong checklist. Khi đóng gói bằng chứng, dùng CSV, 60 log, bảng hash, SDC, netlist và ba SDF của `core_min0`. Lưu báo cáo `-sdfreport` theo từng corner nếu cần chứng minh mức annotation và ghi rõ giới hạn với nhóm thông báo bị ẩn. Bằng chứng vật lý của wrapper Tiny Tapeout nằm ở mục G9.

### G9 — Physical Sign-off

**G9 PASS, đạt 5/5 tiêu chí** trên GDS #3 của `tt_um_hust_apb_uart` tại commit `f2e74e0`. Magic DRC và KLayout DRC độc lập đều có 0 vi phạm, Netgen LVS khớp, OpenROAD báo 0 net và 0 pin vi phạm antenna, GitHub Actions đạt 4/4 job. Tiny Tapeout Precheck đạt 17/17 phép kiểm và cả 8 XML KLayout đều có 0 marker. [Bảng bằng chứng G9](<G7 Result/summary.md#g9--physical-sign-off>) · [KLayout độc lập](build/signoff/g9/drc.klayout.lyrdb) · [Tiny Tapeout Precheck](<G7 Result/G9_precheck_reports/results.md>) · [GDS #3](https://github.com/nktoan2309/hust-apb-uart-g7/actions/runs/46039405039)
